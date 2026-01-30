# Issue #72 – Enhance access logging guide – Summary

## What was successfully implemented (with validation)

- **Access logs to stdout:** Already documented; left unchanged.
- **Access logs to a file:**
  - Uncommented and published in both `access-logging2.2.md` (main) and `access-logging.md` (latest/2.0.x).
  - GatewayParameters use **extraVolumes** and **extraVolumeMounts** (validated against `content/docs/envoy/main/reference/api.md`: Pod.extraVolumes, EnvoyContainer.extraVolumeMounts).
  - Path set to `/var/log/access/access.log` with mount at `/var/log/access` (no longer `/dev/`).
  - Note added that Envoy does not rotate files; recommend stdout/gRPC or a sidecar for production.
- **Access logs to a gRPC service:**
  - Uncommented and published in both doc variants.
  - Prerequisite stated: no sample gRPC server in repo; user must provide an Envoy-compatible ALS (e.g. OpenTelemetry collector or custom service). Links to Envoy ALS proto and OTel collector.
  - Policy YAML uses `grpcService.logName`, `grpcService.backendRef` (name, port) as in the API. ListenerPolicy (main) and HTTPListenerPolicy (latest/2.0.x) used as appropriate.
  - ReferenceGrant mentioned for cross-namespace backendRef.
- **Filtering:** New section describing optional `filter` on access log entries; filter types (statusCodeFilter, durationFilter, headerFilter, etc.) and link to Envoy access log proto and API reference.
- **Multiple outputs:** New section stating up to 16 access log entries per listener with an example (stdout + gRPC).
- **Troubleshooting:** New section for no logs, gRPC issues, and file path/volume issues.
- **Cleanup:** access-logging2.2.md cleanup updated to delete `ListenerPolicy`; access-logging.md cleanup remains `HTTPListenerPolicy`.

## What was partially implemented (with caveats)

- **File-based logging on 2.0.x:** The same file-based section is present in `access-logging.md` (used by latest and 2.0.x). The 2.0.x reference API was not found to document `extraVolumes`/`extraVolumeMounts`. If the 2.0.x controller does not support these fields, file-based logging with GatewayParameters applies only to 2.1.x and 2.2.x; confirm against the 2.0.x CRD/controller.

## What remains blocked (with reasons)

- **Sample gRPC access log server:** Not in this repo. The guide documents the policy and prerequisites and explicitly states that users must provide their own Envoy-compatible ALS. No code or YAML for a sample server was added.
- **Helm volume options:** No Helm chart or `values.yaml` was found in this repository; volume-related options for the gateway proxy were not documented. If they exist in another repo (e.g. kgateway controller), they could be noted for issue #233.

## Recommendations for unblocking / next steps

1. **gRPC:** Add a minimal Envoy-compatible access log server (or OTel collector manifest) in this repo or in the main kgateway repo, and link it from the access logging guide.
2. **2.0.x file-based:** Confirm whether 2.0.x GatewayParameters support `extraVolumes`/`extraVolumeMounts`. If not, add a version note in the file-based section (e.g. “GatewayParameters volume configuration is supported in 2.1.x and later”).
3. **Issue #233:** If Helm exposes volume options for the gateway proxy elsewhere, document or reference them and add a note for issue #233 as requested.

## Files changed

- `assets/docs/pages/security/access-logging2.2.md` – File-based (uncommented, corrected), gRPC (uncommented, prerequisite note), filtering, multiple outputs, troubleshooting, cleanup (ListenerPolicy).
- `assets/docs/pages/security/access-logging.md` – Same content updates; cleanup remains HTTPListenerPolicy.
- `docs/ISSUE-72-PHASE1-REPORT.md` – Phase 1 analysis and implementation notes.
- `docs/_draft_grpc_example.md` – Draft gRPC section (for reference).
- `docs/_draft_file_logging_example.md` – Draft file-based section (for reference).
- `docs/_draft_additional_sections.md` – Draft filtering/troubleshooting (for reference).
