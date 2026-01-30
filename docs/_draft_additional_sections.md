# Draft: Additional sections (validated)

## Filtering

- **API**: AccessLog has optional `filter` (AccessLogFilter). AccessLogFilter has exactly one of: `andFilter`, `orFilter` (each is array of FilterType). FilterType has: `statusCodeFilter`, `durationFilter`, `headerFilter`, `notHealthCheckFilter`, `traceableFilter`, `responseFlagFilter`, `grpcStatusFilter`, `celFilter`. StatusCodeFilter and DurationFilter use ComparisonFilter (op: EQ|GE|LE, value). See [Envoy access log proto](https://www.envoyproxy.io/docs/envoy/v1.33.0/api-v3/config/accesslog/v3/accesslog.proto).

Example idea: log only 5xx or slow requests using orFilter with statusCodeFilter and durationFilter. Exact YAML structure should match CRD (FilterType inside orFilter array).

## Multiple outputs

- **API**: `accessLog` is an array (max 16). You can have multiple entries: e.g. one fileSink to stdout, one grpcService, or multiple fileSinks with different filters.

## Troubleshooting

- No logs: check policy targetRefs (Gateway name/namespace), listener attachment, and that the gateway proxy is the one receiving traffic.
- gRPC: check backendRef (service name, port), ReferenceGrant if cross-namespace, and backend readiness.
- File: ensure path is inside a mounted volume and the process can write (permissions, mount writable).

## Performance

- stdout is efficient for cluster log collection. gRPC can scale better for high throughput. File I/O on shared volumes can be a bottleneck; prefer stdout or gRPC for high traffic.
