# Bitsight Vulnerability Ingestion: End-to-End Report

---

## 1 ▸ Overview of the Bitsight Threats API

Bitsight’s Threats API (v2) provides an **outside-in** view of vulnerabilities observed on the Internet, scoped to the set of companies in your portfolio. Its core endpoints:

| Stage                      | Endpoint                                                      | Description                                                       |
| -------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------- |
| **A. Portfolio Threats**   | `GET /ratings/v2/threats/?category_slug=vulnerability`        | List every CVE affecting at least one company you manage.         |
| **B. Threat → Companies**  | `GET /ratings/v2/threats/{threat_guid}/companies`             | For a given CVE GUID, list all companies with exposure.           |
| **C. Company → Evidence**  | `GET /ratings/v2/threats/{t}/companies/{c}/evidence`          | For a CVE+company pair, show IPs/domains/tenants and timestamps.  |
| **D. Full Catalog (opt.)** | `GET /ratings/v1/threats/catalog?category_slug=vulnerability` | Master list of *all* CVEs & vuln groups Bitsight tracks globally. |

* **GUIDs**

  * `threat_guid`: unique ID for a CVE or “vulnerability group.”
  * `company_guid`: unique ID for an organization in your portfolio.
  * Evidence rows carry no GUID—they’re scoped by `(threat_guid, company_guid)` and identified by `identifier` (IP, FQDN, tenant).

* **Key query params**

  * `category_slug=vulnerability` (single CVEs) vs. `vulnerability_group` (bundled CVEs).
  * Filtering: `first_seen_date_gte`, `severity_gte`, `epss.score`, etc.
  * Pagination: `limit` + either `links.next` (full URL) or standard offset tokens.


---

## 2 ▸ Desired Outcome: Unified Vulnerability Documents

Bitsight’s API is structured as a **hierarchical model** where each level adds contextual enrichment to the previous one. To build a complete picture of observed vulnerabilities across your monitored companies, we must traverse **three nested endpoints**:

```
Threats (CVE-level) → Companies (Company-level exposure) → Evidence (Asset-level detail)
```

The desired end state is a **flat, normalized document** for every unique combination of:

```
(CVE) × (Company) × (Evidence Item)
```

Each document should include all available metadata about:

* The CVE/vulnerability group
* The company exposed
* The specific evidence (IP/domain/tenant/etc)

Let’s now walk through the response schemas and describe how they’re merged.

---

### 2.1 ▸ First Layer – `GET /ratings/v2/threats/`

This endpoint returns a **paginated list of threats** scoped to your Bitsight portfolio.

#### Key data fields per CVE (`results[]` item):

| Field                | Description                                     |
| -------------------- | ----------------------------------------------- |
| `guid`               | Unique Bitsight ID for this CVE or vuln group   |
| `name`               | CVE identifier (e.g., `CVE-2024-20353`)         |
| `first_seen_date`    | First time Bitsight observed the threat         |
| `last_seen_date`     | Most recent sighting                            |
| `severity.level`     | One of: `Low`, `Moderate`, `Material`, `Severe` |
| `severity.details`   | Text field with CVSS (e.g., `"CVSS 8.6"`)       |
| `epss.score`         | EPSS probability score                          |
| `dve.score`          | Deep Vuln Exploitability score                  |
| `evidence_certainty` | Aggregate certainty level across companies      |
| `category.slug`      | Always `"vulnerability"` for our use case       |

#### Example:

```json
{
  "guid": "db72...d46",
  "name": "CVE-2024-20353",
  "first_seen_date": "2023-09-14",
  "last_seen_date": "2024-05-17",
  "severity": {
    "level": "Material",
    "details": "CVSS 8.6"
  },
  "epss": { "score": 0.2 },
  "dve": {
    "score": 0.0,
    "highest_score": 7.57,
    "cti_attributes": [{ "name": "Anonymous", "slug": "is_scanned_by_anonymous_attribute" }]
  }
}
```

---

### 2.2 ▸ Second Layer – `GET /ratings/v2/threats/{threat_guid}/companies`

Given a `threat_guid`, this endpoint returns **all companies** that were exposed to that vulnerability.

#### Key data fields per company:

| Field                | Description                                                                    |
| -------------------- | ------------------------------------------------------------------------------ |
| `company_guid`       | Unique Bitsight company ID                                                     |
| `company_name`       | Company name                                                                   |
| `first_seen_date`    | When this vuln was first seen at this company                                  |
| `last_seen_date`     | When it was last seen                                                          |
| `evidence_certainty` | Certainty Bitsight has that the exposure is real                               |
| `exposure_detection` | One of: `EXPOSED`, `MITIGATED`                                                 |
| `detection_types[]`  | E.g. `early_detection`                                                         |
| `evidence_tags[]`    | Labels indicating type of evidence (e.g., `Software from vulnerable provider`) |

This acts as the **company-level enrichment** of the threat. No asset/IP-level data is shown yet.

#### Example:

```json
{
  "company_guid": "a5e2...481d",
  "company_name": "Black Hills Technologies",
  "first_seen_date": "2023-10-27",
  "last_seen_date": "2023-10-27",
  "evidence_certainty": "POSSIBLE",
  "detection_types": ["early_detection"],
  "evidence_tags": [
    {
      "name": "Software from vulnerable provider in use",
      "slug": "SOFTWARE_FROM_VULNERABLE_PROVIDER_IN_USE"
    }
  ]
}
```

---

### 2.3 ▸ Third Layer – `GET /ratings/v2/threats/{t}/companies/{c}/evidence`

For each `(threat_guid, company_guid)` pair, this endpoint returns a list of **individual evidence items** — typically IPs, domains, or tenant identifiers.

#### Key data fields per evidence row:

| Field                | Description                                               |
| -------------------- | --------------------------------------------------------- |
| `identifier`         | IP address, domain, or cloud tenant ID                    |
| `certainty`          | Confidence Bitsight has in the exposure                   |
| `exposure_detection` | Status (e.g., `EXPOSED`)                                  |
| `detection_type`     | How the evidence was discovered (e.g., `early_detection`) |
| `first_seen_date`    | When this exact asset was first observed                  |
| `last_seen_date`     | Last seen timestamp                                       |
| `evidence_tag.name`  | Description of the exposure context                       |

#### Example:

```json
{
  "identifier": "Black Hills Technologies @ blackhills.com",
  "certainty": "POSSIBLE",
  "exposure_detection": "EXPOSED",
  "detection_type": "early_detection",
  "first_seen_date": "2024-05-02",
  "last_seen_date": "2024-05-13",
  "evidence_tag": {
    "name": "Software from vulnerable provider in use"
  }
}
```

---

### 2.4 ▸ Final Combined Document

To ingest data into Elastic or your SIEM, we build a single flattened document per `(CVE × Company × Evidence)` row by **merging fields from all 3 layers**.

#### Sample output document:

```json
{
  "cve_id": "CVE-2024-20353",
  "cve_guid": "db72...d46",
  "cvss_score": 8.6,
  "severity_level": "Material",
  "epss_score": 0.2,
  "dve_score": 0.0,
  "company_guid": "a5e2...481d",
  "company_name": "Black Hills Technologies",
  "company_exposure_certainty": "POSSIBLE",
  "company_detection_types": ["early_detection"],
  "evidence_tag": "Software from vulnerable provider in use",
  "identifier": "Black Hills Technologies @ blackhills.com",
  "asset_certainty": "POSSIBLE",
  "asset_exposure_detection": "EXPOSED",
  "asset_detection_type": "early_detection",
  "asset_first_seen": "2024-05-02",
  "asset_last_seen": "2024-05-13"
}
```

Every field is sourced deterministically:

| Field Group | Source Endpoint                                        |
| ----------- | ------------------------------------------------------ |
| `cve_*`     | `/ratings/v2/threats`                                  |
| `company_*` | `/ratings/v2/threats/{guid}/companies`                 |
| `asset_*`   | `/ratings/v2/threats/{guid}/companies/{guid}/evidence` |

This allows you to:

* Deduplicate and track exposures by asset
* Correlate EPSS/DVE with detection dates
* Provide context to analysts or risk scorers

---

### 2.5 ▸ Special Notes

* **Evidence count can be large**: Each CVE may apply to 1000+ companies; each company may expose 10s or 100s of identifiers.
* **Pagination** applies at each layer — `?limit=100&offset=…` or `links.next`.
* **Certainty propagation**: Both the `company` and `evidence` levels have `certainty`, which may differ (e.g., POSSIBLE vs. CONFIRMED).
* **Tagging logic**: `evidence_tags` are present both at company level (summary) and per evidence item (more precise).
* **Multiple detection types**: both layers may include one or more mechanisms used for detection.

---

## 3 ▸ Smoke-Testing with **curl**

1. **List the first 5 CVEs** in your portfolio:

   ```bash
   curl -su "$BITSIGHT_TOKEN:" \
     "https://api.bitsighttech.com/ratings/v2/threats/?category_slug=vulnerability&limit=5"
   ```

2. **Pick one** `threat_guid` from that output, then:

   ```bash
   THREAT="<your_threat_guid>"
   curl -su "$BITSIGHT_TOKEN:" \
     "https://api.bitsighttech.com/ratings/v2/threats/$THREAT/companies?limit=5"
   ```

3. **Pick one** `company_guid` from the result, then:

   ```bash
   COMPANY="<your_company_guid>"
   curl -su "$BITSIGHT_TOKEN:" \
     "https://api.bitsighttech.com/ratings/v2/threats/$THREAT/companies/$COMPANY/evidence?limit=10"
   ```

This verifies your token, connectivity, and the three-step data model: CVE → Company → Evidence.

---

## 4 ▸ Conceptual CEL Flow

Because CEL programs run as **state machines** with a single `program` block—and no real loops—we model pagination and nested calls via:

1. **Top-level “Portfolio Threats”**

   * Build URL with `first_seen_date_gte` and `limit=batch_size` (≤100).
   * `GET` request → decode JSON → produce `body.results` list + `links.next`.
   * Emit per-CVE skeleton events or carry GUIDs into `state.threats`.

2. **Second-level “Threat → Companies”**

   * `.map(threat, request("GET", …/threats/{guid}/companies?limit=…))`
   * Nested `.do_request()` inside the first `.as()`, to keep `threat` in scope.
   * Decode JSON → `companies.results` → flatten → propagate `(threat_guid, company_guid)` pairs.

3. **Third-level “Company → Evidence”**

   * Another `.map(company, request("GET", …/…/evidence?limit=…))`
   * Nested inside the companies enrichment, so both `threat` and `company` are in scope.
   * Decode JSON → `evidence.results` → flatten → emit full documents:

     ```cel
     {
       "message": {
         "bitsight": {
           "threat": t,
           "company": c,
           "evidence": e
         }
       }
     }
     ```

4. **State & Pagination**

   * Use `state.want_more` + `state.next` (full URL from `links.next`) to page threats.
   * For companies and evidence, because CEL can’t loop indefinitely, we page *once* up to the max (100). If you need deeper paging, you must either:

     * Expand the CEL state to track `company_next` and `evidence_next` URLs and resume on the next tick, **or**
     * Split into two separate data streams (one to pull threat→company pairs, the other to consume those events and pull evidence).

---

## 5 ▸ Rough CEL Pseudo-Code Sketch

```cel
# 1. Pull CVE list
request("GET", 
  state.want_more
    ? state.next
    : base + "/ratings/v2/threats/?" + {
        "category_slug": ["vulnerability"],
        "limit": [string(state.batch_size)],
        "first_seen_date_gte": [state.cursor.since]
      }.format_query()
)
.do_request().as(resp,
  # 2. Decode & extract
  bytes(resp.Body).decode_json().as(body,
    body.results
      .map(t, 
        # 3. For each CVE, get companies
        request("GET",
          base + "/ratings/v2/threats/" + t.guid + "/companies?limit=100"
        ).do_request().as(cr,
          bytes(cr.Body).decode_json().as(cb,
            cb.results
              .map(c,
                # 4. For each company, get evidence
                request("GET",
                  base + "/ratings/v2/threats/" + t.guid +
                  "/companies/" + c.guid + "/evidence?limit=100"
                ).do_request().as(er,
                  bytes(er.Body).decode_json().as(eb,
                    eb.results.map(e,{
                      "message": {
                        "bitsight": {"threat": t, "company": c, "evidence": e}
                      }
                    })
                  )
                )
              )
              .flatten()
          )
        )
      )
      .flatten()
  )
)
```

* **`.map(...).flatten()`** at each level ensures a single flat `events` list.
* **Error handling** at each `.do_request().as(...)` block should emit a synthetic event on non-200 codes.
* **State updates**:

  * After CVE list, set `state.next` = `body.links.next`, `want_more = body.links.next != null`.
  * Optionally capture the newest `first_seen_date` from `body.results` for cursor resilience.

