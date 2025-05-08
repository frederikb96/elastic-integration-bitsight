# CEL integration guide

## 0 Table of contents

1. **Execution model** – how a CEL program runs inside an Elastic Agent stream  
2. **The runtime objects** – `state`, `request`, `resp`, `body`, helpers  
3. **Building a single-call stream** – the “Hello World” template  
4. **Pagination strategies** – `want_more`, `after`, `links.next`, work-lists  
5. **Nested enrichment calls** – map → request → flatten  
6. **Cursors & deduplication** – timestamps, numeric IDs, composite keys  
7. **Error handling & retries** – surfacing errors as events vs. hard fail  
8. **Authentication recipes** – Header token, OAuth2, cookie dance, Basic  
9. **Rate-limit awareness** – *informational; Elastic Agent ignores it in v8.x*  
10. **Code patterns at a glance** – do’s and don’ts gathered from real repos  
11. **Full end-to-end examples** – copy-ready snippets for common use-cases  
12. **Checklist for finished integrations**

---

## 1 Execution model in a nutshell

```
+----------------------------+
| Agent starts / restarts    |
+-------------+--------------+
              |
              v   (persistent across runs)
         +----------+
         |  state   |  ← mutable map you control
         +----------+
              |
              v
         CEL program
              |
              v
         +-----------+
         |  output   |  = {
         | events    |     events: [] | [{} …],
         | want_more |     want_more: bool,
         | cursor    |     cursor?: {},
         | ...       |     … any other keys become next state unless the key is one of the reserved runtime keys
         +-----------+
```

Note: Only keys not on the reserved list (`events`, `want_more`, `rate_limit`, `error`, `metrics`) are persisted as part of the next `state`. Reserved keys are discarded after the tick.

* The **program** field is evaluated every schedule tick (`interval:`).  
* Whatever the program returns becomes the **next `state`**.  
* If `want_more` is **true** the Agent immediately re-invokes the program (no wait).  
* When `want_more` is **false** the Agent waits for the next `interval`.

---

## 2 Runtime objects & helper functions

| Category            | Names                                                                                               | Notes                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **State & binding** | `state.with({...})`                                                                                 | returns a *new* map = `state` + overrides                               |
| **HTTP requests**   | `request("GET", url)` / `post(...)`                                                               | Build, then call `.with({"Header": {...}})` to set any headers         |
| **Send the call**   | `.do_request()`                                                                                     | Returns a response handle (`resp`)                                      |
| **JSON handling**   | `bytes(resp.Body).decode_json()`                                                                    | Always decode before accessing fields                                   |
| **Variable scope**  | `.as(name, expr)`                                                                                   | Binds `expr` to `name` *inside* the chain                               |
| **Lists**           | `.map(e, …)`                                                                                        | Returns array; remember to `.flatten()` if you nest maps                |
| **Safety**          | `has(x.foo)`, `?`, `optional.of()`                                                                  | Prevent “null has no attribute” errors                                  |
| **Helpers**         | `get_request(url)`<br>`post_request(url, content_type, body)`<br>`dyn(expr)`<br>`duration(str)`      | Built-in helpers for common patterns                                    |

---

## 3 Single–call “Hello World”

```yaml
program: |
  request("GET", state.url + "/objects").with({
    "Header": {"Authorization": ["Bearer " + state.token]}
  }).do_request().as(resp,
    resp.StatusCode == 200 ?
      bytes(resp.Body).decode_json().as(body, {
        "events": body.results.map(r, {"message": r.encode_json()}),
        "want_more": false         // no pagination
      })
    :
      {
        "events": [
          {"error": {"message": "GET failed", "status": resp.StatusCode}}
        ],
        "want_more": false
      }
  )
```

Note: Comments only work at the CEL level, never inside quoted YAML.

---

## 4 Pagination patterns

### 4.1 “after” token (CrowdStrike, Palo Alto)
```cel
"after": state.after,
…
"after": body.meta.pagination.after,
"want_more": has(body.meta.pagination) && body.meta.pagination.after != ""
```

### 4.2 “links.next” full URL (Bitsight, Jira)
```cel
state.want_more ? state.next : state.url + "/…",
…
"next": body.links.next,
"want_more": has(body.links) && body.links.next != ""
```

### 4.3 Work-list (Abnormal `case`, `threat`)
1. Top call returns **IDs only** → stored in `worklist` array.  
2. Second level pops `worklist[next]` until empty.  
3. Keeps `want_more=true` while either list not empty *or* more pages exist.  

### 4.4 Numeric cursor (`start_id`)
Used when API only supports “greater-than X” filters.
```cel
"cursor": {
  "start_id": size(body) == state.page_size ?
    int(body[-1].id) + 1 :
    0
},
"want_more": size(body) == state.page_size
```

---

## 5 Nested enrichment & multi-stage patterns

### 5.1 Nested enrichment calls
```cel
body.items          # ← first call
  .map(it,
    request("GET", base + "/detail?id=" + it.id)
    .do_request().as(dResp,
      dResp.StatusCode == 200 ?
        bytes(dResp.Body).decode_json().as(det, {"message": det.encode_json()})
      :
        {"message": "detail failed"}
    )
  )
  .flatten()        # => [ {"message":…}, … ]
```
*Always* call `.flatten()` after nested `.map()` to keep `events` flat.

### 5.2 Streaming Nested Pagination via Stateful Job Queue
In complex API integrations, data is often paginated at two levels:
* A top-level paginated list of **IDs** (e.g. `/objects?page=1 → [id1, id2]`)  
* For each ID, a second paginated list of **child records** (e.g. `/objects/id1/children?page=1`)

Since CEL lacks loops and recursion, use a **flat job queue in `state.jobs`**. Each run processes one job from the front of the queue and appends or prepends follow-on jobs.

#### 📦 Initial state
All work is represented as a queue of jobs, processed one by one in each program run:

| Job Format                  | Meaning                                |
| --------------------------- | -------------------------------------- |
| `{"type": "id", "page": N}` | Fetch page `N` from the ID list        |
| `["id", N]`                 | Fetch page `N` of children for that ID |

Jobs are processed in **FIFO** order by default: each run takes `jobs[0]`, executes it, and updates the queue using `tail(jobs)`.

On the first run (when `state.jobs` is missing or empty), seed it with the first ID fetch:
```cel
has(state.jobs) && size(state.jobs) > 0 ? state :
  state.with({ jobs: [{"type": "id", "page": 1}] })
```

#### 🔁 Execution loop
```cel
.as(s,
  s.jobs[0].type == "id" ?
    // handle ID page
  :
    // handle child page
)
```

#### ID page handler
```cel
request("GET", state.url + "/objects?page=" + string(s.jobs[0].page))
.do_request().as(resp,
  bytes(resp.Body).decode_json().as(b, {
    "jobs":
      (has(b.next) && b.next != 0 ? [{"type":"id","page":b.next}] : [])
      + b.ids.map(id, [id,1])
      + tail(s.jobs),
    "events": [],
    "want_more": true
  })
)
```

#### Child page handler
```cel
request("GET", state.url + "/objects/" + s.jobs[0][0] + "/children?page=" + string(s.jobs[0][1]))
.do_request().as(resp,
  bytes(resp.Body).decode_json().as(b, {
    "events": b.items.map(c, {"message": c.encode_json()}),
    "jobs":
      (has(b.nextPage) && b.nextPage != 0 ? [[s.jobs[0][0], b.nextPage]] : [])
      + tail(s.jobs),
    "want_more": true
  })
)
```


| Feature               | Benefit                                                |
| --------------------- | ------------------------------------------------------ |
| Stateless per run     | Each job is atomic, easy to retry                      |
| Event streaming       | Emission begins early, no need to prefetch full list   |
| No recursion required | All depth is handled via flat, declarative queueing    |
| Scalable              | Memory usage remains constant regardless of total size |



To get **LIFO** (depth-first), **prepend** new jobs:
```cel
jobs: new_jobs + tail(s.jobs)
```

---

## 6 Cursors & deduplication

| Cursor flavour               | When to use                                    | Example                                              |
| ---------------------------- | ---------------------------------------------- | ---------------------------------------------------- |
| **RFC 3339 timestamp**       | API filter is `timestamp:>"…"`, high precision | Falcon vuln                                          |
| **Date only** (`YYYY-MM-DD`)| API filter only accepts dates                  | Bitsight `first_seen_date_gte`                       |
| **Numeric ID**               | monotonically increasing IDs                  | Auth0 logs (`log_id`)                                |
| **Composite**                | need to track multiple lists                  | Abnormal `threats` stores `next` + `child_next_page` |

Always write cursor fields **inside** `cursor:{…}` to survive restarts. Any field can persist, but only keys under `cursor` get special treatment in Fleet UI and are guaranteed to be hidden from event payloads.

---

## 7 Error handling

*Return an *event* not a hard failure* – keeps the input running.

```cel
{
  "events": [
    { "error": {
        "code": string(resp.StatusCode),
        "message": "GET:" + (size(resp.Body)!=0 ? string(resp.Body) : resp.Status)
      }
    }
  ],
  "want_more": false
}
```

---

## 8 Authentication recipes

| Scheme                           | Snippet                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Header Basic**                 | `request(...).with({"Header": {"Authorization": ["Basic "+(state.user+":"+state.pass).base64()]}})`            |
| **Bearer header**                | `request(...).with({"Header": {"Authorization": ["Bearer "+state.token]}})`                                    |
| **OAuth2 two-step**              | 1) `post(.../oauth/token)`<br>2) store `access_token` in `state` and reuse in headers                             |
| **Cookie dance** (BeyondInsight) | 1) Login → capture `Set-Cookie`<br>2) Pass `Cookie:` header; save cookie in `cursor`                                |
| **API key in query**             | build it into `.format_query()` via key-value map                                                                  |

---

## 9 Rate-limit awareness

*This block is informational; Elastic Agent ignores it in v8.x.*

```cel
"rate_limit": {
  "rate": int(resp.Header["X-RateLimit-Limit"][0]),     // per minute
  "burst": int(resp.Header["X-RateLimit-Remaining"][0]) // tokens left
}
```

---

## 10 Code patterns – distilled rules

1. Prefer a single `request` per nesting level for readability; it is not a hard rule.  
2. **Never mutate `state` in-place** – always use `state.with({...})`.  
3. **Guard** every optional field with `has()` or `?`.  
4. **Emit `events` array** even when empty – avoids `nil` panics in pipelines.  
5. **Reset** pagination tokens when the list is exhausted to avoid loops.  
6. **Cap `batch_size`** at API max; CEL has no while-loop to sub-paginate.  
7. **Use `flatten()`** after any nested `.map()` pattern.  
8. **Put large literal strings** inside `.format_query()`.  
9. **Prefer ISO dates** over epoch seconds for human readability.  
10. **If you need more than two nested paginations → split** into multiple streams.

---

## 11 End-to-end examples

### 11.1  Two-level enrichment with `after` cursor (scanner → detail)

```cel
(
  // pull batch of IDs
  request("GET", base+"/objects?limit="+string(state.size)+"&after="+state.after)
).do_request().as(r,
  r.StatusCode==200 ?
    bytes(r.Body).decode_json().as(list,
      {
        "events":
          list.ids.map(id,
            request("GET", base+"/objects/"+id)
            .do_request().as(d,
              d.StatusCode==200 ?
                {"message": bytes(d.Body)} :
                {"message": {"error":"detail fail", "id":id}.encode_json()}
            )
          ).flatten(),
        "after": list.next,
        "want_more": list.next != ""
      }
    )
  :
    {"events":{"error":{"message":"top fail"}}, "want_more":false}
)
```

### 11.2  Work-list with per-item children (Abnormal `case`-style)

```cel
(
  has(state.work) && size(state.work)>0 ? state :
    request("GET", base+"/root?page="+state.page)
    .do_request().as(r,
      r.StatusCode==200 ?
        bytes(r.Body).decode_json().as(b,{
          "work": b.items.map(i,i.id),
          "page": b.nextPage,
          "next":0
        })
      : {"events":{"error":…},"work":[]}
    )
).as(s,
  s.work==[] ? s :
    request("GET", base+"/child/"+s.work[s.next])
    .do_request().as(cr,
      cr.StatusCode==200 ?
        bytes(cr.Body).decode_json().as(c,{
          "events":[{"message":c.encode_json()}],
          "work": int(s.next)+1<size(s.work)?s.work:[],
          "next": int(s.next)+1<size(s.work)?s.next+1:0,
          "page": s.page,
          "want_more": int(s.next)+1<size(s.work) || s.page!=0
        })
      : {"events":{"error":…},"want_more":false}
    )
)
```

### 11.3  Full Examples


These three annotated programs round out Chapter 11 with concrete, production-tested blueprints for:

* **Work-list, time-window paging (Abnormal)**
* **OAuth2 + Link headers (Auth0)**
* **Cookie session + multi-queue offsets (BeyondInsight)**

They illustrate how far you can push CEL’s functional style while keeping state machine logic declarative and transparent.


#### 11.3-A Abnormal Security – *AI Security Mailbox*

*A two-level “work-list” pattern (parent list → child detail)*

```yaml
config_version: 2
interval: {{interval}}
{{#if enable_request_tracer}}
resource.tracer.filename: "../../logs/cel/http-request-trace-*.ndjson"
resource.tracer.maxbackups: 5
{{/if}}
{{#if proxy_url}}
resource.proxy_url: {{proxy_url}}
{{/if}}
{{#if ssl}}
resource.ssl: {{ssl}}
{{/if}}
{{#if http_client_timeout}}
resource.timeout: {{http_client_timeout}}
{{/if}}
resource.url: {{url}}
state:
  initial_interval: {{initial_interval}}
  page_size: {{page_size}}
  access_token: {{access_token}}
  next_page: 1
redact:
  fields:
    - access_token
program: |
  (
    has(state.worklist) && size(state.worklist) > 0 ?     // ① still processing IDs?
      state                                               //     → skip top call, jump to child
    :
      (
        state.?want_more.orValue(false) ?                 // ② second run of same time-window?
          state                                           //     → keep previous start/end
        :
          state.with({                                    //     first run → compute window
            "start_time":
              state.?cursor.last_timestamp.orValue(       //       ▸ resume from last timestamp
                 (now - duration(state.initial_interval))
                 .format(time_layout.RFC3339)),
            "end_time": now.format(time_layout.RFC3339),
          })
      )
      .as(state,                                           // ③ scoped re-binding
        state.with(
          request("GET",
            state.url.trim_right("/") +
            "/v1/abusecampaigns?" + {                     // ④ top-level LIST call
              "pageSize": [string(state.page_size)],
              "pageNumber": [string(state.next_page)],
              "filter": [
                "lastReportedTime gte " + state.start_time +
                " lte " + state.end_time
              ]
            }.format_query()
          ).with({
            "Header": {
              "Authorization": ["Bearer " + string(state.access_token)]  // ▸ auth header
            }
          }).do_request().as(resp, resp.StatusCode == 200 ?
            bytes(resp.Body).decode_json().as(body, {     // ⑤ success → create work-list
              "worklist": body.campaigns.map(e, e.campaignId),
              "next":     0                                //     index of first child to pull
            })
          :
            {                                              // ⑥ error → synthetic event
              "events": {
                "error": {
                  "code": string(resp.StatusCode),
                  "id": string(resp.Status),
                  "message": "GET:"+(
                    size(resp.Body) != 0 ?
                      string(resp.Body)
                    :
                      string(resp.Status) + ' (' + string(resp.StatusCode) + ')'
                  ),
                },
              },
              "want_more": false,
            }
          )
        )
      )
  )
  .as(state,                                              // ⑦ CHILD request loop
    state.with(
      !has(state.worklist) ? state                         //     abort if top call failed
      : state.next < size(state.worklist) ?
          request("GET",
            state.url.trim_right("/") +
            "/v1/abusecampaigns/" + state.worklist[state.next]  //    /v1/abusecampaigns/{id}
          ).with({
            "Header": {
              "Authorization": ["Bearer " + string(state.access_token)]
            }
          }).do_request().as(resp, resp.StatusCode == 200 ?
            bytes(resp.Body).decode_json().as(body,{
              "events": [{
                "message": body.encode_json()              // one event
              }],
              "cursor": {
                "last_timestamp": state.end_time           // update cursor
              },
              "worklist": int(state.next) + 1 < size(state.worklist) ?
                 state.worklist : [],                      // still items?
              "next": int(state.next) + 1 < size(state.worklist) ?
                 state.next + 1 : 0,
              "next_page": int(state.next) + 1 < size(state.worklist) ?
                 state.next_page : int(state.next_page) + 1,  // same page or next
              "want_more": true
            })
          :
            {
              "events": {
                "error": {
                  "code": string(resp.StatusCode),
                  "id": string(resp.Status),
                  "message": "GET:"+(
                    size(resp.Body) != 0 ?
                      string(resp.Body)
                    :
                      string(resp.Status) + ' (' + string(resp.StatusCode) + ')'
                  ),
                },
              },
              "want_more": false,
            }
          )
      :
        {
          "events": [],
          "want_more": false,
          "next_page": 1                                   // list exhausted
        }
    )
  )
tags:
{{#if preserve_original_event}}
  - preserve_original_event
{{/if}}
{{#if preserve_duplicate_custom_fields}}
  - preserve_duplicate_custom_fields
{{/if}}
{{#each tags as |tag|}}
  - {{tag}}
{{/each}}
{{#contains "forwarded" tags}}
publisher_pipeline.disable_host: true
{{/contains}}
{{#if processors}}
processors:
{{processors}}
{{/if}}

```

**Key take-aways**

| Idea                               | Where      | Why it matters                                                                            |
| ---------------------------------- | ---------- | ----------------------------------------------------------------------------------------- |
| Work-list array (`state.worklist`) | line 1     | Holds *only IDs* of campaigns. Keeps memory small and avoids multi-page child pagination. |
| Two-phase window logic             | lines 7-18 | First run => define `start_time`/`end_time`; subsequent `want_more` cycles reuse them.    |
| Per-item cursor update             | line 45    | Once *all* items of a window are processed the next outer call moves `next_page` forward. |
| Flat events                        | line 40    | Each campaign detail is emitted as one event, wrapped in `{message: …}`.                  |

---

#### 11.3-B Auth0 – *Logs API*

*OAuth2 “pre-flight”, Link-header pagination & dynamic start ID*

```yaml
config_version: 2
interval: {{interval}}
{{#if enable_request_tracer}}
resource.tracer.filename: "../../logs/cel/http-request-trace-*.ndjson"
request.tracer.maxbackups: 5
{{/if}}
{{#if proxy_url}}
resource.proxy_url: {{proxy_url}}
{{/if}}
{{#if ssl}}
resource.ssl: {{ssl}}
{{/if}}
{{#if http_client_timeout}}
resource.timeout: {{http_client_timeout}}
{{/if}}
resource.url: {{url}}
state:
  client_id: {{client_id}}
  client_secret: {{client_secret}}
  look_back: {{initial_interval}}
  want_more: false
  take: {{batch_size}}
redact:
  fields:
    - client_secret
program: |
  state.with(                                           // ① always create a new scope
    post(state.url.trim_right("/") + "/oauth/token",    // ② fetch access-token
      "application/json",
      {
        "client_id":     state.client_id,
        "client_secret": state.client_secret,
        "audience":      state.url.trim_right("/") + "/api/v2/",
        "grant_type":    "client_credentials"
      }.encode_json()
    )
    .as(auth_resp, auth_resp.StatusCode != 200 ?
      { "events": {                                     // ③ auth error
          "error": {
            "code": string(auth_resp.StatusCode),
            "id": string(auth_resp.Status),
            "message": "POST:"+(
              size(auth_resp.Body) != 0 ?
                string(auth_resp.Body)
              :
                string(auth_resp.Status) + ' (' + string(auth_resp.StatusCode) + ')'
            ),
          }
        },
        "want_more": false
      }
    :
      { "Body": bytes(auth_resp.Body).decode_json() }   // ④ token ok
    )
    .as(token,
      has(token.events) ? token                         // if auth failed
      :
      get_request(                                      // ⑤ data call
        state.?next.orValue(                            // bulk: either
          has(state.?cursor.next) ?                     //   ▸ follow rel=next
            state.cursor.next.parse_url().with({
              "RawQuery":
                state.cursor.next.parse_url().RawQuery
                .parse_query().with({ ?"take": has(state.take) ?
                  optional.of([string(state.take)])     //     (keep user take)
                : optional.none()
              }).format_query()
            }).format_url()
          :
            state.url.trim_right("/") + "/api/v2/logs?" + {
              ?"take": has(state.take) ?
                optional.of([string(state.take)])       //   OR ▸ first run
              : optional.none(),
              ?"from": optional.of([                    //     look back X hrs
                "900" +
                (now-duration(state.look_back)).format("20060102150405") +
                "000000000000000000000000000000000000000"  //   “Log ID” prefix
              ])
            }.format_query()
        )
      )
      .with({
        "Header": {
          "Authorization": [token.?Body.token_type.orValue("Bearer") + " " + token.?Body.access_token.orValue("MISSING")],
          "Accept": ["application/json"]
        }
      })
      .do_request().as(resp, resp.StatusCode != 200 ?
        { "events": {                                   // ⑥ data call error
            "error": {
              "code": string(resp.StatusCode),
              "id": string(resp.Status),
              "message": "GET:"+(
                size(resp.Body) != 0 ?
                  string(resp.Body)
                :
                  string(resp.Status) + ' (' + string(resp.StatusCode) + ')'
              ),
            }
          },
          "want_more": false
        }
      :
        { "Body": bytes(resp.Body).decode_json(),
          ?"next": resp.Header.?Link[0].orValue("").as(next,
            next.split(";").as(attrs,
              attrs.exists(attr, attr.contains('rel="next"')) ?
                attrs.map(attr,
                  attr.matches("^<https?://"),
                  attr.trim_prefix('<').trim_suffix('>')
                )[?0]
              : optional.none()
            )
          )
        }
        .as(result, result.with({                        // ⑦ build output state
          "events": result.Body.map(e, {
            "json": {
              "log_id": e.log_id,
              "data": e
            }
          }),
          "cursor": { ?"next": result.?next },
          "want_more": has(result.next) && size(result.Body) != 0
        }).drop("Body"))
      )
    )
  )
tags:
{{#if preserve_original_event}}
  - preserve_original_event
{{/if}}
{{#each tags as |tag|}}
  - {{tag}}
{{/each}}
{{#contains "forwarded" tags}}
publisher_pipeline.disable_host: true
{{/contains}}
{{#if processors}}
processors:
{{processors}}
{{/if}}

```

**Highlights**

| Feature                                          | Why it’s interesting                                                                                              |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **Token fetch every cycle** – no `state` caching | Simpler; the Auth0 token endpoint is cheap and rate-limit tolerant.                                               |
| **Link-header parsing**                          | Standard HTTP `Link: <..>; rel="next"` converted into `cursor.next`.                                              |
| **Dynamic back-fill**                            | First run constructs *synthetic* log-ID (“900yyyymmddhhMM…”) so old data can be pulled without knowing a real ID. |
| **`get_request()` helper**                       | Uses a pre-built URL that already contains query params; easier than `request("GET", …)`.                         |

---

#### 11.3-C BeyondInsight Password Safe – *Asset stream*

*Cookie-based auth **plus** multi-workgroup queue with offset pagination*

```yaml
config_version: 2
interval: {{interval}}
resource.tracer:
  enabled: {{enable_request_tracer}}
  filename: "../../logs/cel/http-request-trace-*.ndjson"
  maxbackups: 5
{{#if proxy_url}}
resource.proxy_url: {{proxy_url}}
{{/if}}
{{#if http_client_timeout}}
resource.timeout: {{http_client_timeout}}
{{/if}}
resource.ssl.renegotiation: freely
resource.url: {{url}}
{{#if ssl}}
resource.ssl: {{ssl}}
{{/if}}
state:
  limit: {{limit}}
  apikey: {{apikey}}
  password: {{password}}
  username: {{username}}
redact:
  fields:
    - apikey
    - password
program: |-
  state.?cursor.cookies.orValue(                      // ① we have cookie cached?
  	// Authenticating using API to retrieve Cookie
  	request("POST", state.url.trim_suffix("/") + "/Auth/SignAppin").with(
  		{
  			"Header": {
  				"Authorization": [
  					"PS-Auth key=" + state.apikey +     //      API key
  					";runas=" + state.username +        //      run-as user
  					((state.?password.orValue("") != "") ? (";pwd=[" + state.password + "];") : ""),  // (opt) password
  				],
  				"Content-Type": ["application/json"],
  			},
  		}
  	).do_request().as(resp,
  		resp.Header["Set-Cookie"]                      // returns Set-Cookie header
  	)
  ).as(cookies,
  	state.?cursor.asset_reqs.orValue(                 // ② queue of (workgroup,offset)
  		request("GET", state.url.trim_suffix("/") + "/Workgroups").with(
  			{
  				"Header": {
  					"Content-Type": ["application/json"],
  					"Cookie": cookies,
  				},
  			}
  		).do_request().as(resp,
  			(resp.StatusCode == 200) ?
  				bytes(resp.Body).decode_json().as(workgroups,
  					workgroups.map(wg, [string(wg.ID), 0])   // start offset=0 per group
  				)
  			:
  				[]                                          // login failed
  		)
  	).as(asset_reqs,
  		(asset_reqs == []) ?                            // ③ nothing to do
  			state.with(
  				{
  					"events": [],
  					"want_more": false,
  					"cursor": {
  						"cookies": cookies,
  					},
  				}
  			)
  		:
  			{
  				"workgroup_id": asset_reqs[0][0],           // ④ pop first tuple
  				"offset": asset_reqs[0][1],
  				"rest_workgroups": tail(asset_reqs),
  			}.as(r,
  				request(
  					"GET",
  					state.url.trim_suffix("/") + "/Workgroups/" + r.workgroup_id + "/Assets?" + {
  						"limit": [string(state.limit)],
  						"offset": [string(r.offset)],
  					}.format_query()
  				).with(
  					{
  						"Header": {
  							"Content-Type": ["application/json"],
  							"Cookie": cookies,
  						},
  					}
  				).do_request().as(assetResp,
  					(assetResp.StatusCode != 200) ?
  						state.with(
  							{
  								"events": {"error": {"message": "Authentication expired or incorrect. Clearing and retrying...", "statuscode": string(assetResp.StatusCode)}},  // bad cookie → clear & retry
  								"want_more": false,
  							}
  						)
  					:
  						bytes(assetResp.Body).decode_json().as(assetBody,
  							(
  								(size(assetBody.Data) + int(r.offset) < int(assetBody.TotalCount)) ?
  									([[r.workgroup_id, int(r.offset) + size(assetBody.Data)]] + r.rest_workgroups)  // ⑤ queue next page / next wg
  								:
  									r.rest_workgroups
  							).as(asset_reqs,
  								state.with(
  									{
  										"events": assetBody.Data.map(e,
  											{
  												"message": e,
  												?"event.original": state.?preserve_original_event.orValue(false) ? optional.of(e.encode_json()) : optional.none(),
  											}
  										),
  										"want_more": true,
  										"cursor": {
  											"cookies": cookies,              // persist cookie
  											"asset_reqs": asset_reqs         // persist queue
  										},
  									}
  								)
  							)
  						)
  				)
  			)
  	)
  )
tags:
{{#if preserve_original_event}}
  - preserve_original_event
{{/if}}
{{#each tags as |tag|}}
  - {{tag}}
{{/each}}
{{#contains "forwarded" tags}}
publisher_pipeline.disable_host: true
{{/contains}}
{{#if processors}}
processors:
{{processors}}
{{/if}}

```

**What makes it stand out**

| Point                       | Detail                                                                                                         |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Cookie cached in cursor** | Login is expensive; cookie persists until 401, then cleared to force re-auth.                                  |
| **Double queue**            | Outer queue = list of workgroups; while a group has > `limit` assets, it re-queues itself with updated offset. |
| **Offset math**             | `offset + size(Data) < TotalCount` decides if more pages are needed inside same group.                         |
| **Tail helper**             | `tail(array)` removes first element; CEL built-in.                                                             |
| **Flexible password**       | If `password` config omitted, the `pwd=[…]` segment is dropped.                                                |

*End result:* the stream walks every workgroup, paginates each fully, **and** survives cookie expiry without manual intervention.

---

## 12 Final checklist before shipping

* [ ] Program emits **only** valid JSON events in `events` array.  
* [ ] Top-level returns *all* keys you want persisted (`cursor`, tokens, etc.).  
* [ ] Pagination stops (`want_more=false`) when data exhausted.  
* [ ] Batch size ≤ vendor limit; nested loops flattened.  
* [ ] All optional accesses guarded with `has()` or `?`.  
* [ ] Error paths publish a single clear event, not crash.  
* [ ] Secrets (tokens) **never** appear in events.  
* [ ] `preserve_original_event` honoured if package supports it.  
* [ ] README lists user-configurable vars (url, token, initial_interval, batch_size…).  
* [ ] Unit test in `test/system` covers: first run, follow-up run, API error.

