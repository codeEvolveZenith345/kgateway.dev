Capture an access log for all the requests that enter the gateway. 

## About access logging

Access logs, sometimes referred to as audit logs, represent all traffic requests that pass through the gateway proxy. The access log entries can be customized to include data from the request, the routing destination, and the response. 

Access logs can be written to a file, the `stdout` stream of the gateway proxy container, or exported to a gRPC server for custom handling. The access logs capture information from requests that the Envoy HttpConnectionManager in your gateway proxy handles.

### Envoy data that can be logged

Envoy exposes a lot of data that can be used when customizing access logs. The following data properties are available for both TCP and HTTP access logging:

* The downstream (client) address, connection information, TLS configuration, and timing
* The backend (service) address, connection information, TLS configuration, timing, and Envoy routing information
* Relevant Envoy configuration, such as rate of sampling (if used)
* Filter-specific context that is published to Envoy's dynamic metadata during the filter chain

### Additional HTTP properties 

When Envoy is used as an HTTP proxy, additional HTTP information is available for access logging, including:

* Request data, including the method, path, scheme, port, user agent, headers, body, and more
* Response data, including the response code, headers, body, and trailers, as well as a string representation of the response code
* Protocol version

## Before you begin

{{< reuse "docs/snippets/prereq.md" >}}

## Access logs to `stdout` {#access-log-stdout-filesink}

You can set up access logs to write to a standard (stdout/stderr) stream. The following example writes access logs to a stdout in the pod of the selected `http` gateway.

1. Create a ListenerPolicy resource to define your access logging rules. The following example writes access logs to the `stdout` stream of the gateway proxy container by using a custom string format that is defined in the `jsonFormat` field. 

   ```yaml 
   kubectl apply -f- <<EOF
   apiVersion: gateway.kgateway.dev/v1alpha1
   kind: ListenerPolicy
   metadata:
     name: access-logs
     namespace: kgateway-system
   spec:
     targetRefs:
     - group: gateway.networking.k8s.io
       kind: Gateway
       name: http
     default:
       httpSettings:
         accessLog: 
           - fileSink:
               path: /dev/stdout
               jsonFormat:
                 start_time: "%START_TIME%"
                 method: "%REQ(X-ENVOY-ORIGINAL-METHOD?:METHOD)%"
                 path: "%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%"
                 protocol: "%PROTOCOL%"
                 response_code: "%RESPONSE_CODE%"
                 response_flags: "%RESPONSE_FLAGS%"
                 bytes_received: "%BYTES_RECEIVED%"
                 bytes_sent: "%BYTES_SENT%"
                 total_duration: "%DURATION%"
                 resp_backend_service_time: "%RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%"
                 req_x_forwarded_for: "%REQ(X-FORWARDED-FOR)%"
                 user_agent: "%REQ(USER-AGENT)%"
                 request_id: "%REQ(X-REQUEST-ID)%"
                 authority: "%REQ(:AUTHORITY)%"
                 backendHost: "%UPSTREAM_HOST%"
                 backendCluster: "%UPSTREAM_CLUSTER%"
   EOF
   ```


   | Setting | Description |
   | ------- | ----------- |
   | `targetRefs`| Select the Gateway to enable access logging for. The example selects the `http` gateway that you created from the sample app guide. |
   | `accessLog` | Configure the details for access logging. You can use multiple `fileSink` configurations for multiple outputs. The example sets up a `fileSink` for standard logging (stdout) in JSON format at `/dev/stdout`. You can also send the access logs to a `grpcService` instead of `fileSink`. |
   | `path` | The path in the gateway proxy to write access logs to, such as `/dev/stdout`. |
   | `jsonFormat` | The structured JSON format to write logs in. For more information about the JSON format dictionaries and command operators you can use, see the [Envoy docs](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage#format-dictionaries). To format as a string, use the `stringFormat` setting instead. If you omit or leave this setting blank, the [Envoy default format string](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage#default-format-string) is used. |
   | `stringFormat` | The string format to write logs in. For more information about the string format and command operators you can use, see the [Envoy docs](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage#config-access-log-format-strings). To format as JSON, use the `jsonFormat` setting instead. If you omit or leave this setting blank, the [Envoy default format string](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage#default-format-string) is used. |

2. Send a request to the httpbin app on the `www.example.com` domain. Verify that your request succeeds and that you get back a 200 HTTP response code.  
   
   {{< tabs tabTotal="2" items="Cloud Provider LoadBalancer,Port-forward for local testing" >}}
   {{% tab tabName="Cloud Provider LoadBalancer" %}}
   ```sh
   curl -i http://$INGRESS_GW_ADDRESS:8080/status/200 -H "host: www.example.com:8080"
   ```
   {{% /tab %}}
   {{% tab tabName="Port-forward for local testing" %}}
   ```sh
   curl -i localhost:8080/status/200 -H "host: www.example.com:8080"
   ```
   {{% /tab %}}
   {{< /tabs >}}
   
   Example output: 
   ```
   HTTP/1.1 200 OK
   access-control-allow-credentials: true
   access-control-allow-origin: *
   date: Fri, 07 Jun 2024 21:10:03 GMT
   x-envoy-upstream-service-time: 2
   server: envoy
   transfer-encoding: chunked
   ```
   
3. Get the logs for the gateway pod and verify that you see a stdout JSON entry for each request that you sent to the httpbin app. 
   
   ```sh
   kubectl -n {{< reuse "docs/snippets/namespace.md" >}} logs deployments/http | tail -1 | jq
   ```
   
   Example output: 
   ```json
   {
     "authority": "www.example.com:8080",
     "bytes_received": 0,
     "bytes_sent": 0,
     "method": "GET",
     "path": "/status/200",
     "protocol": "HTTP/1.1",
     "req_x_forwarded_for": null,
     "request_id": "a6758866-0f26-4c95-95d9-4032c365c498",
     "resp_backend_service_time": "0",
     "response_code": 200,
     "response_flags": "-",
     "start_time": "2024-08-19T20:57:57.511Z",
     "total_duration": 1,
     "backendCluster": "kube-svc:httpbin-httpbin-8000_httpbin",
     "backendHost": "10.36.0.14:8080",
     "user_agent": "curl/7.77.0"
   }
   ```

## Access logs to a file {#access-log-file-filesink}

You can set up access logs to write to a file. This requires a writable volume on the gateway proxy. Use a GatewayParameters resource to add an `extraVolumes` entry to the pod and an `extraVolumeMounts` entry to the Envoy container, then point the access log `path` to a file inside that mount.

1. Create a GatewayParameters resource to add an `access-logs` volume for your gateway proxy.

   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.kgateway.dev/v1alpha1
   kind: GatewayParameters
   metadata:
     name: gateway-config-access-logs
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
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
   EOF
   ```

2. Update the `http` Gateway to use the GatewayParameters that you created.

   ```yaml
   kubectl apply -f- <<EOF
   kind: Gateway
   apiVersion: gateway.networking.k8s.io/v1
   metadata:
     name: http
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
   spec:
     gatewayClassName: kgateway
     infrastructure:
       parametersRef:
         name: gateway-config-access-logs
         group: gateway.kgateway.dev
         kind: GatewayParameters
     listeners:
     - protocol: HTTP
       port: 8080
       name: http
       allowedRoutes:
         namespaces:
           from: All
   EOF
   ```

3. Create a ListenerPolicy resource to define your access logging rules. The following example writes access logs in string format to a file inside the mounted volume.

   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.kgateway.dev/v1alpha1
   kind: ListenerPolicy
   metadata:
     name: access-logs
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
   spec:
     targetRefs:
     - group: gateway.networking.k8s.io
       kind: Gateway
       name: http
     default:
       httpSettings:
         accessLog:
         - fileSink:
             path: /var/log/access/access.log
             stringFormat: ""
   EOF
   ```

   | Setting | Description |
   | ------- | ----------- |
   | `targetRefs` | Select the Gateway to enable access logging for. |
   | `accessLog` | You can use multiple `fileSink` entries for multiple outputs, or use `grpcService` instead of `fileSink`. |
   | `path` | Must be a path inside a volume mounted on the gateway proxy (e.g. inside the mount from step 1). |
   | `stringFormat` | Leave empty for the [Envoy default format string](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage#default-format-string), or use `jsonFormat` for structured output. |

4. Send a request and then check the log file inside the pod:

   ```sh
   kubectl -n {{< reuse "docs/snippets/namespace.md" >}} exec deploy/http -- cat /var/log/access/access.log
   ```

   Envoy does not rotate log files. For long-lived file logging, use a sidecar or log collector, or prefer stdout/gRPC for production.
## Set up access logging to a gRPC service {#access-log-grpc}

You can send access logs to a gRPC service (for example an OpenTelemetry collector or a custom Envoy access log service). This scales better than stdout for high traffic.

**Prerequisites:** A backend that implements the Envoy HTTP gRPC access log service (ALS). This repository does not include a sample gRPC access log server. You can use an [OpenTelemetry collector](https://opentelemetry.io/docs/collector/) with the OTLP gRPC receiver, or implement a service that conforms to the [Envoy access log service proto](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/access_loggers/grpc/v3/als.proto).

1. Create a ListenerPolicy that sends access logs to your gRPC backend. Replace `log-service` and `50051` with your service name and port.

   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.kgateway.dev/v1alpha1
   kind: ListenerPolicy
   metadata:
     name: access-logs
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
   spec:
     targetRefs:
     - group: gateway.networking.k8s.io
       kind: Gateway
       name: http
     default:
       httpSettings:
         accessLog:
         - grpcService:
             logName: "gateway-access-logs"
             backendRef:
               name: log-service
               port: 50051
   EOF
   ```

   If the gRPC service is in another namespace, create a [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/spec/#gateway.networking.k8s.io/v1.ReferenceGrant) so the policy can reference it.

2. Send traffic through the gateway and confirm that logs appear at your gRPC backend.

You can also use the `openTelemetry` access log type to send logs to an OTel collector; see the [API reference]({{< link-hextra path="/reference/api/#opentelemetryaccesslogservice" >}}) and [observability docs]({{< link-hextra path="/observability/otel-stack/" >}}).

## Filtering access logs

You can limit which requests are logged by adding a `filter` to an access log entry. Supported filter types include `statusCodeFilter`, `durationFilter`, and `headerFilter`. Filters are combined with `orFilter` or `andFilter`. See the [Envoy access log proto](https://www.envoyproxy.io/docs/envoy/v1.33.0/api-v3/config/accesslog/v3/accesslog.proto) and the [API reference]({{< link-hextra path="/reference/api/#accesslogfilter" >}}) for the exact structure.

## Multiple access log outputs

You can define up to 16 access log entries per listener. For example, you can write to both stdout and a gRPC service by listing two entries under `accessLog`: one `fileSink` with `path: /dev/stdout` and one `grpcService`.

## Troubleshooting

- **No logs:** Check that the policy `targetRefs` match your Gateway (name and namespace), and that traffic is reaching that gateway.
- **gRPC:** Ensure the `backendRef` service exists and the port is correct. For cross-namespace references, add a ReferenceGrant. Check backend logs for connection or protocol errors.
- **File:** Ensure the log `path` is inside a volume mounted on the gateway proxy (via GatewayParameters `extraVolumeMounts` / `extraVolumes`), and that the path is writable.

## Cleanup

{{< reuse "docs/snippets/cleanup.md" >}}

```sh
kubectl delete ListenerPolicy access-logs -n {{< reuse "docs/snippets/namespace.md" >}}
```




