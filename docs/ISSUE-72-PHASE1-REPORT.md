# Issue #72 – Phase 1: Repository State Analysis Report

## 1. Existing access logging documentation

### Locations

| Version   | Content path                                              | Reuse source                                      |
|-----------|------------------------------------------------------------|---------------------------------------------------|
| **main** (2.2.x) | `content/docs/envoy/main/security/access-logging.md`       | `assets/docs/pages/security/access-logging2.2.md` |
| **latest** (2.1.x) | `content/docs/envoy/latest/security/access-logging.md`   | `assets/docs/pages/security/access-logging.md`    |
| **2.0.x** | `content/docs/envoy/2.0.x/security/access-logging.md`       | `assets/docs/pages/security/access-logging.md`    |

### Current content

- **access-logging.md** (latest / 2.0.x): Uses **HTTPListenerPolicy**, `accessLog` array. Only the **stdout** example is live. “Access logs to a file” and “Set up access logging to a gRPC service” are commented out with `<!-- TODO -->`.
- **access-logging2.2.md** (main): Uses **ListenerPolicy**, `default.httpSettings.accessLog`. Same: only **stdout** is documented; file-based and gRPC sections are commented out with the same TODOs.

### Already documented

- About access logging and Envoy data that can be logged.
- Access logs to stdout: HTTPListenerPolicy (or ListenerPolicy for main) with `fileSink` at `/dev/stdout`, `jsonFormat` and Envoy command operators.
- Cleanup (delete HTTPListenerPolicy / ListenerPolicy).
- Table of settings: `targetRefs`, `accessLog`, `path`, `jsonFormat`, `stringFormat`.

### Not yet documented (commented / TODO)

- Access logs to a **file** (volume mount + file path).
- Access logs to a **gRPC** service.
- No filtering examples, no multiple destinations, no troubleshooting, no performance notes.

---

## 2. Related files and configuration

### gRPC access logging

- **API**: `content/docs/envoy/main/reference/api.md` defines `AccessLog` with `grpcService` _[AccessLogGrpcService]_, and **AccessLogGrpcService** with `backendRef`, `logName`, `authority`, `timeout`, `retryPolicy`, etc.
- **Examples**: Commented gRPC block in both access-logging pages (HTTPListenerPolicy + `grpcService` + `filter.headerFilter`). No other gRPC access log examples in the repo.
- **Sample gRPC server**: Not present. The commented step 1 says “Create or get the details of the gRPC service” and “creates a simple log-test service” but does not provide YAML or a reference to a sample in the repo.

### GatewayParameters and volume mounts

- **API (main)**: GatewayParametersSpec has `kube` → KubernetesProxyConfig, which has:
  - `envoyContainer` (EnvoyContainer): **`extraVolumeMounts`** (array of VolumeMount).
  - `podTemplate` (Pod): **`extraVolumes`** (array of Volume).
- **Path**: `spec.kube.envoyContainer.extraVolumeMounts`, `spec.kube.podTemplate.extraVolumes`.
- **Commented file-based example** uses `volumeMounts` and `volumes` (no “extra”); that does not match the current API and should use **extraVolumeMounts** / **extraVolumes** if we document GatewayParameters-based file logging.
- **2.0.x API**: Grep did not find `extraVolumes` / `extraVolumeMounts` in `content/docs/envoy/2.0.x/reference/api.md`; 2.0.x may not expose these fields in the docs (or they are named differently). File-based logging with GatewayParameters may be main/2.2.x only until confirmed for 2.0.x.

### HTTPListenerPolicy / ListenerPolicy

- **latest / 2.0.x**: HTTPListenerPolicy, `spec.accessLog` (array), max 16 items (main API).
- **main (2.2.x)**: ListenerPolicy, `spec.default.httpSettings.accessLog` (same AccessLog types). HTTPListenerPolicy is deprecated in favor of ListenerPolicy.

### Helm

- No `install/helm/kgateway/values.yaml` (or similar) in this repository. Volume-related options for the gateway proxy were not found here; they may live in the main kgateway controller repo.

---

## 3. Issue #69 artifacts

- GitHub fetch for issue #69 timed out. No local references to “issue 69” or “#69” were found in the repo. The “basic example” update mentioned in the prompt could not be cross-checked.

---

## 4. Checklist: current state vs issue #72 requirements

| Requirement                               | Exists? | Notes |
|-------------------------------------------|--------|-------|
| gRPC example                              | Partial | API supports it; content exists but is commented; no sample gRPC server in repo. |
| File-based output (with volume mounts)    | Partial | Commented section and GatewayParameters snippet exist; API uses `extraVolumes` / `extraVolumeMounts` (not `volumes`/`volumeMounts`). |
| API docs for access logging types        | Yes    | fileSink, grpcService, openTelemetry, filter; AccessLogFilter (statusCodeFilter, durationFilter, headerFilter, etc.) are in main reference. |

---

## 5. Gaps

1. **gRPC**: No deployable sample gRPC access log server; step 1 of the gRPC section is a placeholder. Documenting gRPC is possible, but “prerequisites” must state that users need their own Envoy-compatible gRPC access log service (or link to Envoy/OTel docs).
2. **File-based**: Commented example uses `volumeMounts`/`volumes`; API has `extraVolumeMounts`/`extraVolumes`. Any published file-based example must use the correct field names and note that volume support is via GatewayParameters (and, if applicable, only for main/2.2.x until 2.0.x is confirmed).
3. **Filters / multiple outputs / troubleshooting**: Not documented yet; API supports them (FilterType, multiple accessLog entries).
4. **Issue #233**: If Helm volume options are later found in another repo, they could be noted for issue #233 as requested in the prompt.

---

## 6. API facts (for validation)

- **AccessLog**: `fileSink` | `grpcService` | `openTelemetry`, optional `filter` (AccessLogFilter).
- **AccessLogGrpcService**: `backendRef`, `logName`, `authority`, `timeout`, `retryPolicy`, etc.
- **FileSink**: `path`, `stringFormat`, `jsonFormat`.
- **AccessLogFilter** (FilterType): `statusCodeFilter`, `durationFilter`, `headerFilter`, `notHealthCheckFilter`, `traceableFilter`, `responseFlagFilter`, `grpcStatusFilter`, `celFilter`, `andFilter`, `orFilter`.
- **GatewayParameters (main)**: `spec.kube.envoyContainer.extraVolumeMounts`, `spec.kube.podTemplate.extraVolumes`.
- **ListenerPolicy (main)**: `spec.default.httpSettings.accessLog`. HTTPListenerPolicy (latest/2.0.x): `spec.accessLog`.

---

## Implementation notes (Phase 5)

- **access-logging2.2.md (main):** File-based section uncommented and updated to use `extraVolumes`/`extraVolumeMounts`, path `/var/log/access/access.log`. gRPC section uncommented with prerequisite note (no sample server). Filtering, multiple outputs, troubleshooting, and cleanup (ListenerPolicy) added.
- **access-logging.md (latest/2.0.x):** Same file-based and gRPC updates; cleanup remains HTTPListenerPolicy. Filtering, multiple outputs, troubleshooting added.
- **2.0.x caveat:** `extraVolumes`/`extraVolumeMounts` were not found in the 2.0.x reference API grep. If 2.0.x does not support these GatewayParameters fields, the file-based section may only apply to 2.1.x and 2.2.x; confirm against the controller CRD for 2.0.x.
