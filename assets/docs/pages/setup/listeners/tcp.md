The following guide deploys a sample TCP echo app, sets up a TCP listener on the gateway, and creates a [TCPRoute](https://gateway-api.sigs.k8s.io/guides/tcp) to the sample app.

{{< callout type="warning" >}}
{{< reuse "docs/versions/warn-experimental.md" >}}
{{< /callout >}}

## Before you begin

1. Follow the [Get started guide](/docs/quickstart) to install {{< reuse "docs/snippets/kgateway.md" >}}.

2. Install the experimental channel of the {{< reuse "docs/snippets/k8s-gateway-api-name.md" >}} so that you can use TCPRoutes.

   ```shell
   kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.3.0/experimental-install.yaml
   ```

3. {{< reuse "docs/snippets/prereq-listenerset.md" >}}

   **ListenerSets**: {{< reuse "docs/versions/warn-2-1-only.md" >}} Also, you must install the experimental channel of the Kubernetes Gateway API at version 1.3 or later.

4. Deploy the sample TCP echo app.

   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: v1
   kind: Pod
   metadata:
     labels:
       app: tcp-echo
     name: tcp-echo
     namespace: default
   spec:
     containers:
     - image: soloio/tcp-echo:latest
       imagePullPolicy: IfNotPresent
       name: tcp-echo
     restartPolicy: Always
   ---
   apiVersion: v1
   kind: Service
   metadata:
     labels:
       app: tcp-echo
     name: tcp-echo
     namespace: default
   spec:
     ports:
     - name: http
       port: 1025
       protocol: TCP
       targetPort: 1025
     selector:
       app: tcp-echo
   EOF
   ```

## Set up the Gateway for TCP routes {#tcp-setup}

Create a TCP listener so that the gateway can route TCP traffic. In the following example, all TCP streams on port 8000 of the gateway are forwarded to port 1025 of the example TCP echo service.

If you plan to set up your listener as part of a ListenerSet, keep the following considerations in mind. For more information, see [ListenerSets (experimental)]({{< link-hextra path="/setup/listeners/overview/#listenersets" >}}).
* {{< reuse "docs/versions/warn-2-1-only.md" >}} 
* You must install the experimental channel of the Kubernetes Gateway API at version 1.3 or later.

1. Create a Gateway with a TCP listener. {{< reuse "docs/snippets/agw-gatewayclass-choice.md" >}}
   {{< tabs items="Gateway listeners,ListenerSets (experimental)" tabTotal="2" >}}
   {{% tab tabName="Gateway listeners" %}}
   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: tcp-gateway
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
     labels:
       app: tcp-echo
   spec:
     gatewayClassName: {{< reuse "docs/snippets/gatewayclass.md" >}}
     listeners:
     - protocol: TCP
       port: 8000
       name: tcp
       allowedRoutes:
         kinds:
         - kind: TCPRoute
   EOF
   ```
 
   {{< reuse "docs/snippets/review-table.md" >}}
 
   |Setting|Description|
   |--|--|
   |`spec.gatewayClassName`| The name of the Kubernetes GatewayClass that you want to use to configure the Gateway. When you set up {{< reuse "docs/snippets/kgateway.md" >}}, a default GatewayClass is set up for you. {{< reuse "docs/snippets/agw-gatewayclass-choice.md" >}} |
   |`spec.listeners`|Configure the listeners for this Gateway. In this example, you configure a TCP Gateway that listens for incoming traffic on port 8000. The Gateway can serve TCPRoutes from any namespace. |

   {{% /tab %}}
   {{% tab tabName="ListenerSets (experimental)" %}}

   1. Create a Gateway that enables the attachment of ListenerSets.
   
      ```yaml
      kubectl apply -f- <<EOF
      apiVersion: gateway.networking.k8s.io/v1
      kind: Gateway
      metadata:
        name: tcp-gateway
        namespace: {{< reuse "docs/snippets/namespace.md" >}}
        labels:
          app: tcp-echo
      spec:
        gatewayClassName: {{< reuse "docs/snippets/gatewayclass.md" >}}
        allowedListeners:
          namespaces:
            from: All
        listeners:
        - protocol: TCP
          port: 80
          name: generic-tcp
          allowedRoutes:
            kinds:
            - kind: TCPRoute
      EOF
      ```
   
      {{< reuse "docs/snippets/review-table.md" >}}
   
      |Setting|Description|
      |---|---|
      |`spec.gatewayClassName`|The name of the Kubernetes GatewayClass that you want to use to configure the Gateway. When you set up {{< reuse "docs/snippets/kgateway.md" >}}, a default GatewayClass is set up for you. {{< reuse "docs/snippets/agw-gatewayclass-choice.md" >}}|
      |`spec.allowedListeners`|Enable the attachment of ListenerSets to this Gateway. The example allows listeners from any namespace.|
      |`spec.listeners`|{{< reuse "docs/snippets/generic-listener.md" >}} In this example, the generic listener is configured on port 80, which differs from port 8000 in the ListenerSet that you create later.|
   
   2. Create a ListenerSet that configures a TCP listener for the Gateway.
   
      ```yaml
      kubectl apply -f- <<EOF
      apiVersion: gateway.networking.x-k8s.io/v1alpha1
      kind: XListenerSet
      metadata:
        name: my-tcp-listenerset
        namespace: {{< reuse "docs/snippets/namespace.md" >}}
        labels:
          app: tcp-echo
      spec:
        parentRef:
          name: tcp-gateway
          namespace: {{< reuse "docs/snippets/namespace.md" >}}
          kind: Gateway
          group: gateway.networking.k8s.io
        listeners:
        - protocol: TCP
          port: 8000
          name: tcp-listener-set
          allowedRoutes:
            kinds:
            - kind: TCPRoute
      EOF
      ```
   
      {{< reuse "docs/snippets/review-table.md" >}}
   
      |Setting|Description|
      |--|--|
      |`spec.parentRef`|The name of the Gateway to attach the ListenerSet to. |
      |`spec.listeners`|Configure the listeners for this ListenerSet. In this example, you configure a TCP listener for port 8000. The gateway can serve TCPRoutes from any namespace. |
   {{% /tab %}}
   {{< /tabs >}}

2. Check the status of the Gateway to make sure that your configuration is accepted. Note that in the output, a `NoConflicts` status of `False` indicates that the Gateway is accepted and does not conflict with other Gateway configuration. 
   ```sh
   kubectl get gateway tcp-gateway -n {{< reuse "docs/snippets/namespace.md" >}} -o yaml
   ```

   Example output:

   ```console
   status:
     addresses:
     - type: IPAddress
       value: ${INGRESS_GW_ADDRESS}
     conditions:
     - lastTransitionTime: "2024-11-20T16:01:25Z"
       message: ""
       observedGeneration: 2
       reason: Accepted
       status: "True"
       type: Accepted
     - lastTransitionTime: "2024-11-20T16:01:25Z"
       message: ""
       observedGeneration: 2
       reason: Programmed
       status: "True"
       type: Programmed
   ```

3. Create a ReferenceGrant to allow TCPRoutes to reference the tcp-echo service.

   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.networking.k8s.io/v1beta1
   kind: ReferenceGrant
   metadata:
     name: allow-tcp-route-to-echo
     namespace: default
   spec:
     from:
       - group: gateway.networking.k8s.io
         kind: TCPRoute
         namespace: {{< reuse "docs/snippets/namespace.md" >}}
     to:
       - group: ""
         kind: Service
   EOF
   ```

## Create a TCPRoute

1. Create the TCPRoute resource. 
   {{< tabs items="Gateway listeners,ListenerSets (experimental)" tabTotal="2" >}}
   {{% tab tabName="Gateway listeners" %}}
   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.networking.k8s.io/v1alpha2
   kind: TCPRoute
   metadata:
     name: tcp-route-echo
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
     labels:
       app: tcp-echo
   spec:
     parentRefs:
       - name: tcp-gateway
         namespace: {{< reuse "docs/snippets/namespace.md" >}}
         sectionName: tcp
     rules:
       - backendRefs:
           - name: tcp-echo
             namespace: default
             port: 1025
   EOF
   ```
   {{% /tab %}}
   {{% tab tabName="ListenerSets (experimental)" %}}
   ```yaml
   kubectl apply -f- <<EOF
   apiVersion: gateway.networking.k8s.io/v1alpha2
   kind: TCPRoute
   metadata:
     name: tcp-route-echo
     namespace: {{< reuse "docs/snippets/namespace.md" >}}
     labels:
       app: tcp-echo
   spec:
     parentRefs:
       - name: my-tcp-listenerset
         namespace: {{< reuse "docs/snippets/namespace.md" >}}
         kind: XListenerSet
         group: gateway.networking.x-k8s.io
         sectionName: tcp-listener-set
     rules:
       - backendRefs:
           - name: tcp-echo
             namespace: default
             port: 1025
   EOF
   ```
   {{% /tab %}}
   {{< /tabs >}}

2. Verify that the TCPRoute is applied successfully. 
   
   ```sh
   kubectl get tcproute/tcp-route-echo -n {{< reuse "docs/snippets/namespace.md" >}} -o yaml
   ```

   Example output:
   
   ```console
   status:
     parents:
     - conditions:
       - lastTransitionTime: "2024-11-21T16:22:52Z"
         message: ""
         observedGeneration: 1
         reason: Accepted
         status: "True"
         type: Accepted
       - lastTransitionTime: "2024-11-21T16:22:52Z"
         message: ""
         observedGeneration: 1
         reason: ResolvedRefs
         status: "True"
         type: ResolvedRefs
       controllerName: kgateway.dev/kgateway
       parentRef:
         group: gateway.networking.k8s.io
         kind: Gateway
         name: tcp-gateway
         namespace: {{< reuse "docs/snippets/namespace.md" >}}
         sectionName: tcp
   ```

## Verify the TCP route {#verify-tcp-route}

Verify that the TCP route to the TCP echo app is working.

1. Get the external address of the gateway and save it in an environment variable.
   
   {{< tabs items="Cloud Provider LoadBalancer,Port-forward for local testing" tabTotal="2" >}}
   {{% tab tabName="Cloud Provider LoadBalancer" %}}
   ```sh
   export INGRESS_GW_ADDRESS=$(kubectl get svc -n {{< reuse "docs/snippets/namespace.md" >}} tcp-gateway -o jsonpath="{.status.loadBalancer.ingress[0]['hostname','ip']}")
   echo $INGRESS_GW_ADDRESS   
   ```
   {{% /tab %}}
   {{% tab tabName="Port-forward for local testing" %}}
   ```sh
   kubectl port-forward deployment/tcp-gateway -n {{< reuse "docs/snippets/namespace.md" >}} 8000:8000
   ```
   {{% /tab %}}
   {{< /tabs >}}

2. Send a TCP request to the external address of the TCP gateway on port 8000. You might use a tool such as telnet or netcat as in the following example.

   {{< tabs items="Cloud Provider LoadBalancer,Port-forward for local testing" tabTotal="2" >}}
   {{% tab tabName="Cloud Provider LoadBalancer" %}}
   ```sh
   nc $INGRESS_GW_ADDRESS 8000
   ```
   {{% /tab %}}
   {{% tab tabName="Port-forward for local testing" %}}
   ```sh
   nc localhost 8000
   ```
   {{% /tab %}}
   {{< /tabs >}} 

   The output is an open session for you to send more requests.

3. Enter any string to verify that the TCP echo service "echoes," returning the same string back.

   ```console
   hello
   ```

   Example output:

   ```console
   hello
   hello
   ```

## Configure TLS Termination with TCPRoute {#tls-termination}

You can configure TLS termination on a TCP listener, which allows the gateway to decrypt TLS traffic before forwarding it to backend services over plain TCP. This is useful when you want the gateway to handle TLS encryption/decryption, while backend services communicate using unencrypted TCP.

### Before you begin

In addition to the prerequisites in the main guide, you need:
- A TLS certificate and private key for the hostname you want to secure

### Create a TLS Secret

Create a Kubernetes secret that contains your TLS certificate and private key. The following example creates a self-signed certificate for `example.com`.

```shell
# Generate a self-signed certificate (for testing only)
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/C=US/ST=California/L=San Francisco/O=Example Inc./CN=example.com" \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com"

# Create the Kubernetes secret
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key \
  -n {{< reuse "docs/snippets/namespace.md" >}}
```

{{< callout type="info" >}}
For production use, you should use certificates from a trusted Certificate Authority (CA) instead of self-signed certificates.
{{< /callout >}}

### Set up the Gateway with TLS listener

Create a Gateway with a TLS listener that terminates TLS connections. {{< reuse "docs/snippets/agw-gatewayclass-choice.md" >}}

```yaml
kubectl apply -f- <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: tls-tcp-gateway
  namespace: {{< reuse "docs/snippets/namespace.md" >}}
  labels:
    app: tls-tcp-echo
spec:
  gatewayClassName: {{< reuse "docs/snippets/gatewayclass.md" >}}
  listeners:
  - name: tls-listener
    protocol: TLS
    port: 8443
    hostname: example.com
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: tls-secret
    allowedRoutes:
      kinds:
      - kind: TCPRoute
EOF
```

{{< reuse "docs/snippets/review-table.md" >}}

|Setting|Description|
|--|--|
|`spec.gatewayClassName`|The name of the Kubernetes GatewayClass that you want to use to configure the Gateway. When you set up {{< reuse "docs/snippets/kgateway.md" >}}, a default GatewayClass is set up for you. {{< reuse "docs/snippets/agw-gatewayclass-choice.md" >}}|
|`spec.listeners[].protocol`|Set to `TLS` to accept TLS connections on this listener.|
|`spec.listeners[].port`|The port number for the TLS listener. In this example, TLS traffic is accepted on port 8443.|
|`spec.listeners[].hostname`|The hostname for Server Name Indication (SNI). Only TLS connections with this hostname will be accepted.|
|`spec.listeners[].tls.mode`|Set to `Terminate` to decrypt TLS traffic at the gateway. The gateway forwards unencrypted TCP traffic to backend services.|
|`spec.listeners[].tls.certificateRefs`|Reference to the Kubernetes secret containing the TLS certificate and private key.|
|`spec.listeners[].allowedRoutes`|Configure the listener to accept TCPRoute resources.|

### Create a TCPRoute

Create a TCPRoute that attaches to the TLS listener and routes traffic to your backend service.

```yaml
kubectl apply -f- <<EOF
apiVersion: gateway.networking.k8s.io/v1alpha2
kind: TCPRoute
metadata:
  name: tls-tcp-route
  namespace: {{< reuse "docs/snippets/namespace.md" >}}
  labels:
    app: tls-tcp-echo
spec:
  parentRefs:
  - name: tls-tcp-gateway
    namespace: {{< reuse "docs/snippets/namespace.md" >}}
    sectionName: tls-listener
  rules:
  - backendRefs:
    - name: tcp-echo
      namespace: default
      port: 1025
EOF
```

{{< reuse "docs/snippets/review-table.md" >}}

|Setting|Description|
|--|--|
|`spec.parentRefs[].name`|The name of the Gateway resource.|
|`spec.parentRefs[].sectionName`|The name of the specific listener on the Gateway. This must match the listener name configured in the Gateway (e.g., `tls-listener`).|
|`spec.rules[].backendRefs`|The backend services to route traffic to after TLS termination. The gateway forwards unencrypted TCP traffic to these backends.|

### Verify TLS termination

Verify that TLS termination is working correctly.

1. Get the external address of the gateway and save it in an environment variable.
   
   {{< tabs items="Cloud Provider LoadBalancer,Port-forward for local testing" tabTotal="2" >}}
   {{% tab tabName="Cloud Provider LoadBalancer" %}}
   ```sh
   export INGRESS_GW_ADDRESS=$(kubectl get svc -n {{< reuse "docs/snippets/namespace.md" >}} tls-tcp-gateway -o jsonpath="{.status.loadBalancer.ingress[0]['hostname','ip']}")
   echo $INGRESS_GW_ADDRESS   
   ```
   {{% /tab %}}
   {{% tab tabName="Port-forward for local testing" %}}
   ```sh
   kubectl port-forward deployment/tls-tcp-gateway -n {{< reuse "docs/snippets/namespace.md" >}} 8443:8443
   ```
   {{% /tab %}}
   {{< /tabs >}}

2. Send a TLS request to the gateway. You can use `openssl s_client` to test TLS connectivity.

   {{< tabs items="Cloud Provider LoadBalancer,Port-forward for local testing" tabTotal="2" >}}
   {{% tab tabName="Cloud Provider LoadBalancer" %}}
   ```sh
   openssl s_client -connect $INGRESS_GW_ADDRESS:8443 -servername example.com
   ```
   {{% /tab %}}
   {{% tab tabName="Port-forward for local testing" %}}
   ```sh
   openssl s_client -connect localhost:8443 -servername example.com
   ```
   {{% /tab %}}
   {{< /tabs >}}

   The output shows the TLS handshake details and certificate information. After the handshake completes, you can type any string to send data through the TLS connection.

3. Enter any string to verify that the TCP echo service responds.

   ```console
   hello
   ```

   Example output:

   ```console
   hello
   hello
   ```

4. Type `CTRL+C` to exit the `openssl s_client` session.

{{< callout type="info" >}}
**Note about self-signed certificates:** When using self-signed certificates for testing, you may see warnings about certificate verification. This is expected. For production use, always use certificates from a trusted CA.
{{< /callout >}}

## Cleanup

{{< reuse "docs/snippets/cleanup.md" >}}

```shell
kubectl delete -A gateways,tcproutes,pod,svc -l app=tcp-echo
```





