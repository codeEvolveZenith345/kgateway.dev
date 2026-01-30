# Draft: gRPC access logging (validated)

## Prerequisites

- A gRPC service that implements the Envoy access log service (ALS) protocol. kgateway does not ship a sample access log server; you can use an OpenTelemetry collector with the OTLP gRPC receiver, or implement an Envoy-compatible ALS. See [Envoy HTTP gRPC access log](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/access_loggers/grpc/v3/als.proto).
- Gateway and sample app (e.g. httpbin) as in the sample app guide.

## Policy (HTTPListenerPolicy / ListenerPolicy)

- **latest/2.0.x**: Use `HTTPListenerPolicy`, `spec.accessLog` with `grpcService`.
- **main (2.2.x)**: Use `ListenerPolicy`, `spec.default.httpSettings.accessLog` with `grpcService`.

Fields (from API): `grpcService.backendRef` (required), `grpcService.logName`, `grpcService.authority`, `grpcService.timeout`, `grpcService.retryPolicy`. Optional `filter` (AccessLogFilter) e.g. to log only certain requests.

## Verification

- Apply policy, send traffic, confirm logs appear at the gRPC backend (e.g. OTel collector or custom service).

## Blocker note

There is no sample gRPC access log server in this repository. The guide can document the policy YAML and prerequisites; users must provide their own Envoy-compatible ALS backend.
