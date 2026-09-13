# Helm chart for the deployment of WSO2 Integrator: MI - v4.5.0

This module contains the Helm resources required to deploy WSO2 Integrator: MI v4.5.0 in a Kubernetes environment.

## Prerequisites

- WSO2 Product Docker images required for the deployment.
- It is recommended to push your own images to the cloud provider's container registry (ACR, ECR, etc.) as a best practice. Refer [U2 documentation](https://updates.docs.wso2.com/en/latest/updates/how-to-use-docker-images-to-receive-updates/) for any additional information. 

**Note** that you need a valid WSO2 subscription to obtain the U2 updated docker images from the WSO2 private registry.

- A running Kubernetes cluster (AKS, EKS, etc.)

- **Traffic Routing**: You can use either Ingress or Gateway API for routing traffic:

    **Option 1: Ingress (Enabled by Default)** - Using [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/deploy/):

    ```yaml
    wso2:
      ingress:
        enabled: true
        ingressClassName: "nginx"
        annotations:
          nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
      gatewayAPI:
        enabled: false
    ```

    **Option 2: Gateway API (Recommended)** - Using a [Gateway API](https://gateway-api.sigs.k8s.io/) compatible controller (e.g. [Envoy Gateway](https://gateway.envoyproxy.io/), [NGINX Gateway Fabric](https://github.com/nginx/nginx-gateway-fabric)):
    > Gateway API is the successor to Ingress and the recommended standard for traffic management in Kubernetes.

    Prerequisites:
    ```bash
    # Install Gateway API CRDs
    kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/standard-install.yaml

    # Install a Gateway controller (example: Envoy Gateway)
    helm install eg oci://docker.io/envoyproxy/gateway-helm \
      --version v1.2.1 -n envoy-gateway-system --create-namespace
    ```

    Configuration (Gateway created automatically by the chart):
    ```yaml
    wso2:
      deployment:
        hostname: "mi.example.com"     # Hostname for the Gateway listener
      ingress:
        enabled: false
      gatewayAPI:
        enabled: true
        # createGateway: true          # Default - creates Gateway automatically
        gatewayClassName: "envoy"      # Must match your installed GatewayClass
        # If tlsSecret is empty, a self-signed cert is auto-generated for dev/local. For production, provide a cert-manager managed secret.
        backendTLS:
          enabled: true                # MI backend uses HTTPS
    ```

    Or use an existing shared Gateway:
    ```yaml
    wso2:
      deployment:
        hostname: "mi.example.com"
      ingress:
        enabled: false
      gatewayAPI:
        enabled: true
        createGateway: false           # Use external Gateway
        gatewayName: "shared-gateway"      # Name of the Gateway resource (user-defined or shared)
        gatewayNamespace: "infrastructure" # Namespace of the Gateway resource (user-defined or shared)
    ```

    > **Gateway Rate limiting Support**
    > - Gateway API rate limiting (`wso2.gatewayAPI.ratelimit.*`) is only supported with **Envoy Gateway** (`gatewayClassName: "envoy"`).
    > The chart now renders an Envoy Gateway-compatible BackendTrafficPolicy for rate limiting. NGINX Gateway Fabric is not supported.
    >
    > - If you use the default settings, rate limiting will be applied via Envoy Gateway.
    
    See [EXAMPLES.md](./EXAMPLES.md#gateway-api-recommended) for detailed Gateway API configurations.

- If you are enabling secure vault configurations for the product, you need to configure the secret manager service of the respective cloud provider. Since the secrets are encrypted using the internal keystore password, that password should be included in the key vault so that it can be resolved using a CSI driver when the helm charts are deployed.

- For AWS, you need to deploy the `secrets-store-csi-driver-provider` and create the necessary IAM policies, OIDC providers, and IAM service accounts. Please refer the [documentation](https://github.com/aws/secrets-store-csi-driver-provider-aws) for more information and steps to follow.

## Supported Cluster providers

Currently, the MI helm charts are tested with the following cluster providers,

* [Amazon Elastic Kubernetes Service (EKS)](https://aws.amazon.com/eks/)

    Refer [EKS Configs](./EXAMPLES.md#amazon-elastic-kubernetes-service-eks) section to configure the required parameters to run MI in EKS.

* [Azure Kubernetes Service (AKS)](https://azure.microsoft.com/en-us/services/kubernetes-service/)

    Refer [AKS Configs](./EXAMPLES.md#azure-kubernetes-service-aks) section to configure the required parameters to run MI in AKS.

* [Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine)

    Refer [GKE Configs](./EXAMPLES.md#google-kubernetes-engine-gke) section to configure the required parameters to run MI in GKE.

* [Red Hat OpenShift](https://docs.redhat.com/en/documentation/openshift_container_platform) (including Azure Red Hat OpenShift and ROSA)

    Refer [Deploying on OpenShift](#deploying-on-openshift) below.

## Deploying on OpenShift

OpenShift runs standard Ingress resources, so the chart's Ingress path is used as-is: the
cluster ingress operator watches Ingress objects through the `openshift-default` IngressClass
(controller `openshift.io/ingress-to-route`) and reconciles **one Route per Ingress path** onto
the HAProxy router. The chart therefore does not declare a Route of its own.

Two things about OpenShift differ from a vanilla Kubernetes cluster and both will otherwise
leave you with a pod that never starts or a hostname that never answers. Enabling
`wso2.openshift.enabled` handles both:

| Area | Why OpenShift differs | What the chart does |
|------|----------------------|---------------------|
| Pod admission | The default `restricted-v2` SCC runs the container under an arbitrary UID from the namespace range. The WSO2 MI image owns `$WSO2_SERVER_HOME` as `wso2carbon(10802)` and does not relax group permissions, so that UID cannot read or write the product directory. | Creates a ServiceAccount and binds it to the `nonroot-v2` SCC, which keeps every other restriction but allows the image's own non-root UID. |
| AppArmor | RHCOS ships SELinux, not AppArmor. On Kubernetes 1.30+ the chart's `appArmorProfile: RuntimeDefault` makes the kubelet reject the pod with `Cannot enforce AppArmor: AppArmor is not enabled on the host`. | Omits the AppArmor settings entirely. |
| TLS to the pod | MI serves HTTPS on both the pass-through (8253) and management (9164) ports. The generated Route defaults to `edge` termination, which sends plaintext to those HTTPS listeners. | Adds `route.openshift.io/termination: reencrypt` plus a destination CA so the router re-encrypts and verifies. |

### Quick start

```bash
oc new-project wso2-mi

helm install mi ./mi -n wso2-mi \
  -f mi/values_openshift.yaml \
  --set wso2.deployment.hostname=mi.$(oc get ingresses.config/cluster -o jsonpath='{.spec.domain}')
```

`mi/values_openshift.yaml` enables `wso2.openshift.enabled`, selects the `openshift-default`
IngressClass and turns off the Gateway API path. Verify with:

```bash
oc get pods -n wso2-mi                     # 1/1 Running
oc get ingress,route -n wso2-mi            # two Routes: / and /management
curl https://<hostname>/management         # {"WSO2 Micro Integrator": "...", "ManagementApi": "Active"}
```

### Edge certificate (what clients see)

Leave `wso2.ingress.tlsSecret` empty and the router serves its own wildcard certificate for
`*.apps.<cluster-domain>`, which on ARO and ROSA is already publicly trusted — no extra
configuration is needed. Set `tlsSecret` to a `kubernetes.io/tls` secret only when you serve MI
on a custom domain.

> **Note**: leave `tlsSecret` empty rather than setting it to `""`-with-a-`tls`-block by hand. An
> Ingress carrying a TLS entry whose `secretName` is empty makes the ingress-to-route controller
> treat the secret as missing, and it then creates **no Route at all** — the Ingress is admitted
> and nothing serves the hostname. The chart omits `spec.tls` unless `tlsSecret` is set.

### Backend certificate (router to pod)

With `reencrypt` termination the router verifies the certificate MI presents. The OpenShift
router is started with `DEFAULT_DESTINATION_CA_PATH` pointing at the service-CA bundle, so a
reencrypt Route **without** its own `destinationCACertificate` is verified against that bundle
and fails against MI's self-signed keystore certificate. The chart therefore always supplies one:

* By default it creates a Secret from the bundled [confs/backend-ca.crt](./confs/backend-ca.crt),
  which matches the stock WSO2 keystore.
* When you mount your own keystore through `wso2.deployment.JKSSecretName`, point
  `wso2.openshift.route.destinationCACertificate.secretName` at a Secret holding the matching
  certificate under the **`tls.crt`** key.

```bash
oc create secret generic mi-backend-ca -n wso2-mi --from-file=tls.crt=my-mi-cert.pem

helm upgrade mi ./mi -n wso2-mi -f mi/values_openshift.yaml \
  --set wso2.deployment.hostname=<hostname> \
  --set wso2.deployment.JKSSecretName=mi-keystores \
  --set wso2.openshift.route.destinationCACertificate.secretName=mi-backend-ca
```

If the certificate does not match — or has expired — the Route is admitted but every request
returns **503**, and the MI log shows `I/O error: (unknown_ca) Received fatal alert: unknown_ca`.
That message means the router rejected the pod's certificate; regenerate the keystore and update
the destination CA Secret to match.

> **Note**: the default `wso2carbon.jks` shipped inside a WSO2 MI image is a long-lived
> self-signed certificate and may already be expired in older images. Check it before debugging
> anything else:
> ```bash
> oc exec -n wso2-mi <pod> -- keytool -list -rfc -alias wso2carbon \
>   -keystore $WSO2_SERVER_HOME/repository/resources/security/wso2carbon.jks \
>   -storepass wso2carbon | openssl x509 -noout -subject -dates
> ```

### Routing notes

* The Ingress exposes `/` (pass-through, 8253) and `/management` (management API, 9164). A `404`
  from `/` with an `activityid` response header is MI answering normally when no Carbon
  Application is deployed there; a `503` is the router failing to reach the pod.
* The generated Routes use `insecureEdgeTerminationPolicy: Redirect`, so plain HTTP is redirected
  to HTTPS. This is set by the ingress-to-route controller and is not configurable per Ingress.
* `passthrough` termination cannot serve two paths on one hostname, and `edge` sends plaintext to
  an HTTPS listener. Keep `reencrypt` unless MI is reconfigured to serve plain HTTP.

### Gateway API on OpenShift

The chart can route through Gateway API instead of Ingress
([values_openshift_gateway.yaml](./values_openshift_gateway.yaml)), but on OpenShift the
Ingress approach above is the better default. Two platform constraints drive that:

**1. The Gateway API CRDs are owned by the cluster.** OpenShift 4.19+ installs the Gateway
API *standard* channel and adds a ValidatingAdmissionPolicy,
`openshift-ingress-operator-gatewayapi-crd-admission`, that rejects any third-party attempt
to create or modify a `gateway.networking.k8s.io` CRD:

```
customresourcedefinitions.apiextensions.k8s.io "gateways.gateway.networking.k8s.io" is forbidden:
  ValidatingAdmissionPolicy 'openshift-ingress-operator-gatewayapi-crd-admission' denied request:
  Gateway API Custom Resource Definitions are managed by the Ingress Operator and may not be modified
```

So a controller's Helm chart must be installed with `--skip-crds`. Its *own* API group is
not affected — Envoy Gateway's `gateway.envoyproxy.io` CRDs install normally and are needed
for `wso2.gatewayAPI.ratelimit`.

**2. `wso2.gatewayAPI.backendTLS` cannot be enabled.** BackendTLSPolicy
(`gateway.networking.k8s.io/v1alpha3`) is an *experimental* channel resource, so it is not
present and cannot be added. Enabling backend TLS fails at install time:

```
Error: UPGRADE FAILED: resource mapping not found for kind "BackendTLSPolicy"
  in version "gateway.networking.k8s.io/v1alpha3": ensure CRDs are installed first
```

Because Gateway API has no other way to originate TLS to a backend, the chart routes to
MI's **plaintext** listeners when `backendTLS` is disabled — port 8290 for pass-through and
9201 for the management API, which MI also serves over HTTP. Traffic between the gateway and
the pod is then unencrypted inside the cluster. The Ingress approach does not have this
limitation: a reencrypt Route keeps router-to-pod TLS.

> **Note**: the gateway must not be pointed at MI's TLS ports while `backendTLS` is off. That
> combination makes the gateway speak plaintext to an HTTPS listener; MI logs
> `I/O error: Unrecognized SSL message, plaintext connection?` and every client sees a 503.

**3. A Gateway gets its own load balancer.** It does not use the OpenShift router, so
`*.apps.<cluster-domain>` DNS does not resolve to it and the router's wildcard certificate
does not apply. Point DNS at the Gateway's own address (`oc get gateway <name> -n <ns>`) and
supply a certificate for it through `wso2.gatewayAPI.tlsSecret`.

#### Prerequisites

The OpenShift-native implementation is preferable when available — create a GatewayClass with
the OpenShift controller and the Ingress Operator installs and manages istiod for you:

```bash
oc apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: openshift-default
spec:
  controllerName: openshift.io/gateway-controller/v1
EOF
oc get gatewayclass openshift-default -o wide
```

This pulls istiod from `registry.redhat.io`, so the cluster pull secret must carry Red Hat
credentials. Without them the GatewayClass stays `Accepted=Unknown` and istiod sits in
`ImagePullBackOff` with `unauthorized: Please login to the Red Hat Registry`. Add them via
**Cluster Settings → Global configuration → Pull secret**, or:

```bash
oc get secret pull-secret -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d
```

For Envoy Gateway instead, install it with the OpenShift adjustments — `--skip-crds`, its own
CRDs applied separately, and its fixed UID 65532 allowed:

```bash
oc adm policy add-scc-to-group nonroot-v2 system:serviceaccounts:envoy-gateway-system
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.7.0 \
  -n envoy-gateway-system --create-namespace --skip-crds
helm pull oci://docker.io/envoyproxy/gateway-helm --version v1.7.0 --untar
oc apply --server-side -f gateway-helm/crds/generated/     # gateway.envoyproxy.io CRDs
oc apply -f ../envoy-gatewayClass.yaml                     # GatewayClass "envoy"
oc create namespace envoy-gateway                          # Helm will not create it
```

Then deploy MI:

```bash
helm install mi ./mi -n wso2-mi-gw \
  -f mi/values_openshift_gateway.yaml \
  --set wso2.deployment.hostname=<hostname pointing at the Gateway address>
```

### Hardening: making the image `restricted-v2` compatible

Binding `nonroot-v2` is the least-privileged option that works with the image as built. The
stricter long-term fix is to rebuild the MI image so it runs under an arbitrary UID, by giving the
product directory group-root ownership and group-equals-user permissions:

```dockerfile
RUN chown -R 10802:0 ${WSO2_SERVER_HOME} && chmod -R g=u ${WSO2_SERVER_HOME}
USER 10802
```

Use a **numeric** `USER`. With a named `USER`, the kubelet cannot reconcile it against the chart's
`runAsNonRoot: true` and fails the container with
`CreateContainerConfigError: ... image has non-numeric user (wso2carbon), cannot verify user is non-root`.
Once the image is arbitrary-UID safe, set `wso2.openshift.serviceAccount.bindSCC: false` and
`wso2.deployment.securityContext.enableRunAsUser: false` to fall back to `restricted-v2`.

## Connecting MI to the Integration Control Plane (ICP)

WSO2 MI can be connected to the [WSO2 Integration Control Plane (ICP)](https://wso2.com/integration/integration-control-plane/) for centralized monitoring and management of MI deployments.

Enable the `icp` configuration block and provide the required connection details:

```yaml
wso2:
  config:
    icp:
      enabled: true
      # Shared secret obtained from the ICP management console
      secret: "<secret-key>"         
      icpUrl: "https://<icp-host>:9445"
```

**`secret`** — The shared secret key generated by ICP when registering a new MI runtime group. Obtain it from the ICP management console under **MI Groups → Add Group**.

**`icpUrl`** — The HTTPS URL of the ICP management API (port `9445`). This URL must be reachable from within the MI pods.

- **ICP deployed in the same Kubernetes cluster** — Use the Kubernetes service DNS name:

    ```
    https://<cloudName>-<icp-release-name>:9445
    ```

    The ICP service name is `<cloudName>-<release-name>`, where `cloudName` defaults to `cloud`. For example, if ICP is installed with release name `icp`, the service name is `cloud-icp` and the URL is:

    ```
    https://cloud-icp:9445
    ```

    If ICP was installed with a custom `cloudName` (e.g. `cloudName: prod`) and release name `icp`, the service name is `prod-icp`.

- **ICP deployed externally** (different cluster, on-premises, or managed endpoint) — Provide the full reachable URL:

    ```
    https://icp.example.com:9445
    ```

> **Note:** Ensure the Kubernetes NetworkPolicy (if any) allows egress from MI pods to the ICP host on port `9445`.

### Trusting ICP's Certificate

ICP uses HTTPS for its management API (port `9445`). By default it uses a self-signed certificate, which MI's JVM will reject with an SSL handshake error. Choose one of the following approaches:

#### Local Development — Disable SSL verification

```yaml
wso2:
  config:
    icp:
      sslVerify: false
```

> **Warning:** Never use `sslVerify: false` in production. It disables all certificate validation.

#### Production Deployment — Trust ICP's CA certificate

> **Note:** If ICP's certificate is signed by a **publicly trusted CA** (Let's Encrypt, DigiCert, etc.), no configuration is needed. MI's JVM already trusts all major public CAs and the SSL handshake will succeed automatically. The steps below are only required when ICP uses a **self-signed or private CA certificate**.

**Step 1 — Extract ICP's CA certificate (if you don't already have it)**

```bash
kubectl exec -n <namespace> deployment/<icp-deployment-name> -- \
  keytool -export -noprompt -alias wso2carbon \
    -keystore /home/wso2carbon/wso2-integration-control-plane-2.0.0/conf/security/wso2carbon.jks \
    -storepass wso2carbon -rfc \
  > icp.crt
```

**Step 2 — Create a Kubernetes secret with the certificate:**

```bash
kubectl create secret generic <any-name-you-choose> \
  --from-file=ca.crt=icp.crt \
  -n <namespace>
```

> **Note:** The secret must expose the CA certificate under the key `ca.crt`. This is the standard key name used by Kubernetes TLS secrets and cert-manager CA secrets.

**Step 3 — Set `caCertSecretName` in your values:**

```yaml
wso2:
  config:
    icp:
      caCertSecretName: "<created-secret-name>"
```

The chart mounts that secret into the MI pod and imports the certificate into MI's truststore at startup. If `caCertSecretName` is not set, no cert is mounted and SSL will fail unless you set `sslVerify: false`.

> **Note:** If you use a custom JKS via `wso2.deployment.JKSSecretName`, ensure the truststore password in `wso2.config.trustStore.primary.password` matches your JKS password.

## Helm chart configurations

The [values.yaml](./values.yaml) file contains the basic required parameters to deploy MI in a Kubernetes environment.

The [values_full.yaml](./values_full.yaml) file contains all the parameterize configurations. You may refer [CONFIG](./CONFIG.md) for full chart configurations. 

The [values_openshift.yaml](./values_openshift.yaml) file is an overlay for OpenShift clusters using Ingress, and [values_openshift_gateway.yaml](./values_openshift_gateway.yaml) is the Gateway API equivalent; apply either on top of the defaults with a second `-f`. See [Deploying on OpenShift](#deploying-on-openshift).

The [EXAMPLES](./EXAMPLES.md) file contains sample configurations which can be used as values for the Helm chart for different use cases.

## Contributing

1. Update the necessary k8s template file in [templates](./templates/) or the configuration file in [confs](./confs/). If the new paramter is optional, make sure to add the necessary check conditions.

2. Update the [values_full.yaml](./values_full.yaml) accordingly.

3. Run the following command to generate the docs.

    >**Note**: If `helm-docs` is not installed, refer [Installation](https://github.com/norwoodj/helm-docs#installation) first.
    >
    >```
    >helm-docs -f values_full.yaml -o CONFIG.md
    >```
