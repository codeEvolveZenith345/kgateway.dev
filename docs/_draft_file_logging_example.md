# Draft: File-based access logging (validated)

## Volume configuration (GatewayParameters)

- **API (main/2.2.x)**: GatewayParameters uses `spec.kube.envoyContainer.extraVolumeMounts` and `spec.kube.podTemplate.extraVolumes` (not `volumeMounts`/`volumes`). See reference API Pod and EnvoyContainer.
- **2.0.x**: extraVolumes/extraVolumeMounts were not found in 2.0.x reference; file-based logging with GatewayParameters may be 2.2.x only.

Example (main):

```yaml
spec:
  kube:
    envoyContainer:
      extraVolumeMounts:
        - name: access-logs
          mountPath: /var/log/access
    podTemplate:
      extraVolumes:
        - name: access-logs
          emptyDir: {}
```

Then use a file path inside the mount, e.g. `path: /var/log/access/access.log`. Avoid mounting over `/dev/` for the whole device; use a dedicated directory.

## Log rotation

Envoy does not rotate files; use a sidecar or host path with external rotation, or use stdout and let the platform collect logs.
