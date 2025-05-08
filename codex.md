<!--
  Codex.md: Tracking file for the Bitsight Vulnerability integration.
  Update this file with each set of changes to keep a high-level summary of progress.
-->
# Codex — Bitsight Vulnerability Integration

> **Purpose**: This file captures the current state of the Bitsight Vulnerability Elastic integration,
> summarizing completed work and outlining next steps. It should be updated with each new change.

## 🏗️ Completed Tasks

- **Root Package**
  - Updated `manifest.yml`:
    - Set `description` to explain ingestion from Bitsight Threats API.
    - Configured `policy_templates` for CEL input (type `cel`).
    - Moved global configuration vars (`url`, `token`, `enable_request_tracer`, `proxy_url`, `ssl`) into `policy_templates.inputs.vars`.

- **Data Stream: `vulnerability`**
  - `data_stream/vulnerability/manifest.yml`:
    - Switched `input` to `cel`, added `template_path: cel.yml.hbs`.
    - Removed `url` and `token` vars (now configured globally).
    - Defined `vars`: `batch_size`, `interval`, `initial_interval`, `tags`, `preserve_original_event`, `processors`.
      • Enhanced var definitions with `description`, `required`, and `show_user` flags.
  - `agent/stream/cel.yml.hbs`:
    - Added guards around optional `resource.rate_limit` settings.
    - Ensured robust error handling and depth-first pagination per the Bitsight API spec.
  - `elasticsearch/ingest_pipeline/default.yml`:
    - Replaced sample pipeline with one that sets `event.category: vulnerability` and appends `error.message` on failures.
  - Fields definitions:
  - Fields definitions:
    - Updated `base-fields.yml` to include `value` for `data_stream.type`, `data_stream.dataset`, and `data_stream.namespace`.
    - Kept `base-fields.yml` for standard ECS and data_stream metadata.
    - Created `fields/fields.yml` defining groups for `threat`, `company`, and `evidence` with all relevant sub-fields.

- **Development Scaffolding**
  - **Build config**: `_dev/build/build.yml` with ECS dependency stub.
  - **Docs**: `_dev/build/docs/README.md` describing the integration, data stream usage, and EPM macros (`event`, `fields`).
  - **Sample Event**: `data_stream/vulnerability/sample_event.json` reflecting a full `(threat × company × evidence)` document with `@timestamp`.
  - **Pipeline Tests**: Under `data_stream/vulnerability/_dev/test/pipeline`:
    - `test-vulnerability.log`: raw input event fixture.
    - `test-vulnerability.log-expected.json`: expected output adding `event.category`.

## ✅ Current Status

- **Pipeline tests** (`elastic-package test pipeline`) should pass for the basic event mapping.
- **Linting** (`elastic-package lint`) and **formatting** are clean for the changes introduced.
- **Package build** and **install** succeed without errors.

## 🔜 Next Steps

1. **Enrich ingest pipeline**:
   - Flatten nested `message` payload into top-level ECS fields (e.g., `threat.guid`, `company.company_guid`, `evidence.identifier`).
   - Add processors for type coercion, renaming, and field cleanup.
2. **Expand Testing**:
   - Add static tests (`elastic-package test static`).
   - Add asset tests (`elastic-package test asset`).
   - Implement system tests with a mocked Bitsight API (`elastic-package test system`).
3. **Kibana Objects**:
   - Develop dashboards, saved searches, and visualizations.
   - Export Kibana assets via `elastic-package export kibana`.
4. **Documentation & Samples**:
   - Enhance `README.md` with setup instructions, environment variables, and examples.
   - Provide example Kibana JSON objects for users.

> _Tip_: After completing any of the above tasks, update **this** `codex.md` to reflect new achievements.