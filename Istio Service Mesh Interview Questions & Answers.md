# Istio Service Mesh, AKS Traffic Management and NGINX: Senior DevOps/SRE Interview Guide

> **How to use:** Answers are written in natural first-person interview language. The architecture and incident examples are representative enterprise scenarios, **not verified accounts of incidents you personally handled**. Customize any claim about production implementation, incident ownership, or tooling to your actual PwC/AKS work. Your stated background: end-to-end Istio setup at PwC; AKS with Helm-managed Istio sidecars, ingress gateway and upgrades; NGINX ingress and reverse proxy experience.

## 1. Service Mesh and Istio fundamentals

### Q1. What is a service mesh and why would you use one?
**Say:** "A service mesh manages service-to-service communication without requiring each application team to implement the same networking logic. In a microservices environment, I use it for consistent mTLS, traffic policies, canary routing, telemetry, and resilience. It becomes valuable when many teams operate services with different languages and release cycles."

**Enterprise example:** An order API calls inventory, payment and notifications. Istio provides consistent traffic controls and visibility between those services. A mesh does not replace good application design, authentication or network security.

### Q2. Explain your hands-on Istio experience. What did you configure personally?
**Say:** "At PwC, I worked on end-to-end Istio setup for enterprise applications. On AKS, I've installed the sidecar-based mesh using Helm, configured the Istio ingress gateway, enabled sidecar injection, validated service connectivity and worked on Istio upgrades. My operational focus is making sure routing, TLS, workload health and proxy configuration all agree. I troubleshoot with kubectl, istioctl, application logs and Envoy proxy logs."

**Follow-up detail to be ready with:**
1. Installed `base`, `istiod`, and `gateway` charts in the correct order.
2. Enabled injection with a namespace label or revision label, then restarted workloads to inject sidecars.
3. Verified pods had app + `istio-proxy`, and checked `istioctl proxy-status`.
4. Applied Gateway/VirtualService/DestinationRule and tested host/path routing.
5. Checked PeerAuthentication and AuthorizationPolicy where security policies were required.
6. Planned upgrades with compatibility checks, staged validation, rollback and gateway review.

**Credibility tip:** Only describe production canary rollouts, strict mTLS or authorization policies as *personally implemented* if you actually configured them. Otherwise say "I understand and have tested this configuration."

### Q3. How does Istio work with Envoy?
**Say:** "Istiod is the control plane; Envoy is the data plane. In sidecar mode, Envoy runs beside the app and intercepts eligible inbound and outbound traffic. Istiod supplies service discovery, routes, clusters, endpoints, policies and workload certificates. Envoy then handles forwarding, mTLS, retries and telemetry."

- **Control plane:** `istiod` distributes xDS configuration and issues workload certificates through its CA functionality.
- **Data plane:** Envoy enforces policies and sends telemetry.
- **Debug:** `istioctl proxy-status`, `istioctl proxy-config routes|clusters|endpoints|listeners POD -n NAMESPACE`.

### Q4. North-south vs east-west traffic?
**Say:** "North-south is client-to-cluster traffic, usually entering via a cloud load balancer and ingress gateway. East-west is communication between internal services, or between services in different clusters. Istio sidecars primarily control east-west traffic; gateways can also manage north-south and cross-cluster traffic."

### Q5. Kubernetes Ingress vs service mesh?
**Say:** "Ingress defines how external HTTP(S) requests reach services; a controller such as NGINX implements it. A mesh manages service-to-service traffic and policies inside the platform. We can use NGINX Ingress at the edge and Istio for internal calls, or an Istio gateway at the edge. They solve overlapping but different problems."

**Nuance:** Kubernetes Ingress is an API, not a proxy product. Gateway API is another modern Kubernetes traffic API.

### Q6. VirtualService vs DestinationRule?
**Say:** "VirtualService tells Envoy *where and when to route* traffic, such as matching a path or splitting 90/10 between versions. DestinationRule describes *policies for the selected destination*, including subsets, load balancing, connection pools, outlier detection and TLS settings."

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payments
spec:
  host: payments.default.svc.cluster.local
  subsets:
  - name: v1
    labels: {version: v1}
  - name: v2
    labels: {version: v2}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payments
spec:
  hosts: [payments.default.svc.cluster.local]
  http:
  - route:
    - destination: {host: payments.default.svc.cluster.local, subset: v1}
      weight: 90
    - destination: {host: payments.default.svc.cluster.local, subset: v2}
      weight: 10
```

**Check:** Subset labels must match actual pod labels and endpoints must be ready.

### Q7. What is ServiceEntry?
**Say:** "ServiceEntry registers an external or otherwise non-Kubernetes service in Istio's registry so proxies can recognize and apply traffic policies to it. For example, a payment API calls a third-party HTTPS endpoint. I can define that host and port in ServiceEntry. It does not by itself guarantee secure egress or block every unknown destination."

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: partner-api
spec:
  hosts: [api.partner.example]
  location: MESH_EXTERNAL
  ports:
  - {number: 443, name: https, protocol: HTTPS}
  resolution: DNS
```

### Q8. How do you control service-to-service traffic?
**Say:** "I separate routing, transport security and authorization. VirtualService controls routes; DestinationRule controls destination behavior; PeerAuthentication sets inbound mTLS mode; AuthorizationPolicy restricts which identities can call a workload. I also validate Kubernetes Services, labels, ports and NetworkPolicies because mesh policy is only one layer."

**Example:** Only `orders-sa` in namespace `shop` may call the `payments` workload. Apply a destination-side AuthorizationPolicy with a `source.principals` match for `cluster.local/ns/shop/sa/orders-sa`, and verify the payment pods carry the policy selector labels. Test both allowed and denied callers.

### Q9. How would you implement canary or weighted routing?
**Say:** "I deploy v2 alongside healthy v1, label the versions, define subsets in DestinationRule and route a small percentage through VirtualService. I watch request volume, 5xx, p95/p99 latency and business transactions. If the signals are good, I progressively increase the weight. If not, I restore 100% to v1 and investigate."

**Example progression:** 95/5 → 90/10 → 75/25 → 50/50 → 0/100. Actual steps depend on traffic volume and approval. For low traffic, percentage splits can be statistically noisy.

### Q10. How do retries, timeouts and circuit breaking work?
**Say:** "Timeouts bound how long the proxy waits. Retries can recover from transient failures, but only when retrying the operation is safe. Circuit-breaking controls limit connections or requests, and outlier detection temporarily ejects unhealthy endpoints. I tune these together so retries don't overload a failing dependency."

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payments-resilience
spec:
  hosts: [payments.default.svc.cluster.local]
  http:
  - timeout: 5s
    retries:
      attempts: 2
      perTryTimeout: 2s
      retryOn: connect-failure,refused-stream,unavailable
    route:
    - destination: {host: payments.default.svc.cluster.local}
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payments-pool
spec:
  host: payments.default.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 200
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
```

**Caution:** These values are illustrative, not universal production defaults. Retry budgets and idempotency matter, especially for payments.

## 2. mTLS and security

### Q11. What is mTLS and why is it important?
**Say:** "With normal TLS, the client validates the server certificate. With mutual TLS, both sides authenticate each other. In Istio, workload identities are represented by certificates, so services can encrypt traffic and verify the identity of the caller. This is important for zero-trust communication and reducing the risk of impersonation or traffic interception."

**Nuance:** mTLS authenticates workload identity, not an end user. AuthorizationPolicy is still needed to control access.

### Q12. How would you enable mTLS between Kubernetes services?
**Say:** "First I confirm both workloads are enrolled in the mesh and proxies are healthy. Istio typically enables automatic mTLS between meshed workloads. After validating compatibility, I can enforce STRICT inbound mTLS through PeerAuthentication. I then test a meshed client and a non-meshed client and check policy behavior."

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: shop
spec:
  mtls:
    mode: STRICT
```

```bash
kubectl get pods -n shop -o wide
kubectl get peerauthentication -A
kubectl get destinationrule -A
istioctl proxy-status
istioctl authn tls-check <client-pod>.shop payments.shop.svc.cluster.local  # only on versions that support this command
```

**Caution:** STRICT can break traffic from clients without sidecars or other mesh-compatible mTLS support. Roll out per workload/namespace and validate first.

### Q13. Service A cannot reach Service B after enabling mTLS. What do you do?
**Say:** "I start by confirming whether the failure is TLS-specific or a general connectivity problem. I check whether both pods have sidecars, whether PeerAuthentication is STRICT, and whether a DestinationRule is overriding TLS incorrectly. I inspect the Envoy logs and config for handshake failures. Then I check AuthorizationPolicy and Kubernetes endpoints. I fix the policy or enrollment mismatch rather than simply disabling mTLS."

**Practical sequence:**
```bash
kubectl get pods -n shop -o wide
kubectl get svc,endpointslices -n shop
kubectl get peerauthentication,authorizationpolicy,destinationrule -A
kubectl logs -n shop <service-a-pod> -c istio-proxy --tail=100
kubectl logs -n shop <service-b-pod> -c istio-proxy --tail=100
istioctl proxy-status
istioctl proxy-config clusters <service-a-pod> -n shop
istioctl analyze -A
```

**Likely causes:** missing sidecar, STRICT policy with plaintext client, incorrect TLS mode, stale xDS config, cert/identity problem, denied authorization, wrong service port protocol.

### Q14. How are certificates handled within the service mesh?
**Say:** "Istiod's CA functionality issues short-lived workload certificates to proxies, and the proxies rotate them automatically. The identity is tied to the workload service account, often represented as a SPIFFE-style principal. I verify certificate health, trust roots and rotation during incidents or upgrades. For enterprise PKI, Istio can be integrated with a custom CA or external CA setup."

**Important distinction:** Workload mTLS certificates are different from the public TLS certificate on an ingress gateway. Gateway TLS secrets may be managed with cert-manager or another approved certificate process.

### Q15. PeerAuthentication vs AuthorizationPolicy vs RequestAuthentication?
**Say:** "PeerAuthentication controls how a workload accepts mTLS. AuthorizationPolicy decides whether a request is allowed based on identity and request attributes. RequestAuthentication validates JWTs for application requests. I use them together when I need transport identity, access control and token validation."

## 3. Kubernetes traffic flow and troubleshooting

### Q16. Walk through external client to AKS application traffic.
**Say:** "The client resolves the application DNS name to the public or private load balancer IP. Traffic reaches the Azure Load Balancer, then the NGINX or Istio ingress gateway service and its gateway pod. The gateway matches the hostname/path, forwards to the Kubernetes service destination, and traffic reaches a ready application pod. With Istio sidecars, the proxy enforces relevant routing and security policies before the app receives the request. The response returns through the reverse path."

**Trace:** Client → DNS → Azure Load Balancer → ingress gateway → Service/endpoints → destination Envoy → app.

**Nuance:** Exact packet handling depends on CNI, kube-proxy/eBPF dataplane, gateway type and TLS termination mode.

### Q17. How does service-to-service traffic flow inside Kubernetes?
**Say:** "Service A resolves Service B through cluster DNS, usually to the Service ClusterIP. Kubernetes service networking chooses a ready backend endpoint. With Istio sidecars, outbound traffic is intercepted by Envoy, which may route directly to a destination pod IP using Istio's endpoint discovery. The destination Envoy validates mTLS and applicable policy before passing traffic to the application."

### Q18. A service suddenly returns 503 or 504. How do you troubleshoot?
**Say:** "First I determine scope and recent changes: one route or all routes, one namespace or all, and whether it started after deployment, certificate rotation or mesh upgrade. Then I trace the request hop by hop. A 503 often indicates an unavailable upstream, no healthy endpoints, a reset or a connection failure. A 504 usually points to a gateway timeout waiting for upstream response. I check gateway and sidecar logs, endpoint readiness, Envoy clusters and application latency. I stabilize service first, then document the root cause."

```bash
kubectl get pods,svc -n shop -o wide
kubectl get endpointslices -n shop
kubectl describe pod <pod> -n shop
kubectl logs <pod> -n shop -c istio-proxy --since=15m
kubectl logs <pod> -n shop -c <app-container> --since=15m
kubectl get virtualservice,destinationrule,gateway -A
istioctl proxy-status
istioctl proxy-config endpoints <gateway-or-client-pod> -n <namespace>
```

**Envoy response flags to recognize:** `UH` no healthy upstream, `UF` upstream connection failure, `UT` upstream request timeout, `NR` no route, `UO` upstream overflow. Exact flag meanings depend on Envoy version and context.

### Q19. How do you isolate DNS vs Service vs Istio/Envoy vs TLS vs app?
**Say:** "I isolate one layer at a time. First resolve DNS. Next check the Service port and ready endpoints. Then test the app directly from a suitable debug pod or via port-forward where permitted. After that I inspect Envoy routes, clusters and endpoints, then mTLS and authorization policies. Finally I compare application logs and latency. The goal is to find the first hop that fails."

| Layer | What I check | Typical symptom |
|---|---|---|
| DNS | `nslookup service.namespace.svc.cluster.local` | Name cannot resolve |
| Service/endpoints | `kubectl get svc,endpointslices -n NS` | No ready backends or wrong port |
| Network | NetworkPolicy, CNI, firewall, NSG | Connect timeout |
| Istio route | `istioctl proxy-config routes POD -n NS` | 404 / `NR` |
| Envoy upstream | `proxy-config clusters/endpoints` and proxy logs | 503 / `UH` / `UF` |
| TLS/mTLS | PeerAuthentication, DestinationRule, proxy logs | Handshake or identity failure |
| Application | App logs, readiness, thread pools, DB calls | Slow response / app 5xx |

**Test example:**
```bash
kubectl exec -n shop <debug-pod> -- nslookup payments.shop.svc.cluster.local
kubectl exec -n shop <debug-pod> -- curl -sv --max-time 5 http://payments.shop.svc.cluster.local:8080/health
```

### Q20. What logs and metrics do you check for mesh incidents?
**Say:** "I check gateway Envoy access logs first to see the response code, response flags, upstream cluster and request duration. Then I compare source and destination sidecar logs with application logs. In Prometheus I look at request rate, 4xx/5xx rate, latency, TCP connections and upstream health. Kiali helps visualize the failing service edge, and tracing helps identify the slow downstream call."

**Useful metrics:** `istio_requests_total`, `istio_request_duration_milliseconds` (where available), Envoy upstream connection/error metrics, Kubernetes pod restarts, CPU/memory, readiness failures.

**Commands:**
```bash
kubectl logs -n istio-system deploy/istio-ingressgateway -c istio-proxy --tail=100  # adjust deployment name
kubectl logs -n shop <pod> -c istio-proxy --tail=100
istioctl proxy-status
istioctl proxy-config routes <pod> -n shop
istioctl proxy-config endpoints <pod> -n shop
```

**Nuance:** Access logs and telemetry pipelines must be configured; absence of logs does not prove absence of traffic.

## 4. NGINX experience

### Q21. What is your hands-on NGINX experience?
**Say:** "I've worked with NGINX Ingress in Kubernetes for exposing enterprise applications, host/path routing and TLS termination. I've also used NGINX as a reverse proxy on a Linux VM for a maintenance-page scenario. My operational work includes DNS mapping, certificate configuration, upstream connectivity and troubleshooting 404, 502 and 504 responses."

### Q22. How have you used NGINX for reverse proxying and load balancing?
**Say:** "NGINX receives the client request, chooses an upstream backend and forwards the request. I've used host-based routing and TLS termination for applications. When troubleshooting, I verify `server_name`, location rules, upstream target, DNS, backend health and the access/error logs. For multiple backends, NGINX can distribute traffic using round-robin or other supported algorithms."

**Illustrative standalone NGINX config:**
```nginx
upstream app_backend {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
}
server {
    listen 80;
    server_name app.example.com;
    location / {
        proxy_pass http://app_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Note:** Production configuration should include approved TLS, health checks as supported, timeouts and trusted-proxy header handling.

### Q23. How is NGINX Ingress different from Istio/Envoy?
**Say:** "NGINX Ingress is typically the entry proxy that routes external traffic into Kubernetes. Envoy in Istio sidecar mode runs with workloads and enforces service-to-service policies. Istio also has an ingress gateway, which commonly uses Envoy. NGINX is strong for reverse proxy and edge ingress; Istio adds mesh-wide identity, mTLS, traffic policy and telemetry."

### Q24. When would you use NGINX versus Envoy?
**Say:** "If the requirement is straightforward ingress, reverse proxying or a maintenance site, NGINX is often simpler. If the requirement is mesh-wide traffic control, workload identity, mTLS and canary releases across microservices, I prefer Istio with Envoy. I choose based on complexity, operating cost, team capability and security needs, not because one is universally better."

### Q25. NGINX returns 502 or 504. How would you debug it?
**Say:** "I check the NGINX error log for connection refused, name resolution, upstream prematurely closed connection or timeout. Then I verify upstream address/port, endpoint health, firewall rules, TLS to upstream and application response time. A 502 often means a bad upstream response or connection failure; a 504 means the upstream did not respond in time. I don't just increase timeouts until I understand the bottleneck."

```bash
nginx -t
sudo tail -n 100 /var/log/nginx/error.log
sudo tail -n 100 /var/log/nginx/access.log
curl -vk --connect-timeout 3 https://app.example.com/
```

## 5. Additional senior-level interviewer questions

### Q26. Explain a production-style Istio Helm installation on AKS.
**Say:** "I check Kubernetes/Istio compatibility and cluster capacity, then install Istio base CRDs, istiod and a separately managed gateway using version-pinned Helm charts. I configure injection on selected namespaces, deploy a test workload, verify xDS synchronization and test both internal and external routes. I keep values files in Git and validate resource requests, PDBs, replicas, monitoring and rollback procedures before onboarding critical workloads."

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
helm upgrade --install istio-base istio/base -n istio-system --create-namespace --version <VERSION> --wait
helm upgrade --install istiod istio/istiod -n istio-system --version <VERSION> -f istiod-values.yaml --wait
helm upgrade --install istio-ingressgateway istio/gateway -n istio-ingress --create-namespace --version <VERSION> -f gateway-values.yaml --wait
kubectl get pods -n istio-system
kubectl get pods -n istio-ingress
istioctl proxy-status
```

**Important:** `<VERSION>` is a placeholder; validate a supported release and chart/value compatibility. Gateway names, namespaces and Helm values depend on your deployment.

### Q27. How do you upgrade Istio with minimal downtime?
**Say:** "I first confirm the supported upgrade path and back up Helm values, manifests and current versions. I run `istioctl analyze`, check proxy health, PDBs, gateway replicas and traffic baselines. For a revision-based canary upgrade, I install a new control-plane revision, move a test namespace to the new revision and restart its workloads gradually. I validate mTLS, routing, gateway traffic and telemetry before migrating the remaining workloads. Only after all proxies have moved do I retire the old revision."

**For Helm:** Use the documented Helm revision-based process for the installed Istio release, and upgrade separately managed gateway deployments in a controlled sequence. Avoid mixing in-place and revision-based commands without a clear plan.

**Rollback:** Restore namespace revision labels and roll workloads back to the previous revision if it remains installed; restore gateway Helm release/config as needed. CRD changes may not be automatically reversible.

### Q28. What is the difference between sidecar and ambient mode?
**Say:** "Sidecar mode injects Envoy into each workload pod. Ambient mode avoids per-pod sidecars: ztunnel provides secure L4 connectivity, and optional waypoint proxies provide L7 policies and routing. Sidecar gives mature per-workload L7 capabilities, while ambient can reduce sidecar operational overhead. I would choose based on feature compatibility, policy requirements and upgrade support."

**Honest positioning:** My stated hands-on AKS implementation is sidecar-based; ambient knowledge should not be presented as production ownership unless applicable.

### Q29. Why is a VirtualService configured but traffic still goes to the wrong version?
**Say:** "I check whether the request host matches the VirtualService host, whether the gateway binding is correct, whether route precedence is as expected and whether the DestinationRule subsets match pod labels. Then I inspect Envoy's actual route and endpoint configuration, not just the YAML. I also check whether another VirtualService conflicts with the same host."

```bash
kubectl get virtualservice,destinationrule -A
kubectl get pods -n shop --show-labels
istioctl proxy-config routes <source-pod> -n shop
istioctl proxy-config endpoints <source-pod> -n shop
istioctl analyze -A
```

### Q30. What happens if istiod goes down?
**Say:** "Existing Envoy proxies generally continue forwarding with their last accepted configuration, so the data plane does not immediately stop. But new proxies, config updates and certificate-related operations can be affected. I check istiod replicas, readiness, resource pressure, control-plane connectivity and certificate expiry, and restore the control plane urgently."

### Q31. How would you restrict access to a sensitive payments API?
**Say:** "I use a dedicated service account for the caller, enable mTLS and configure a destination AuthorizationPolicy allowing only that identity. I verify that unauthorized callers are denied, and I also apply Kubernetes NetworkPolicy and application-level authorization where required. For JWT-based user authentication, I use RequestAuthentication plus appropriate authorization rules."

**Example destination-side policy:**
```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-orders
  namespace: shop
spec:
  selector:
    matchLabels: {app: payments}
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/shop/sa/orders-sa"]
```

**Caution:** An ALLOW policy restricts matched workloads to matching traffic; confirm the namespace, trust domain, service accounts and any other required callers before rollout.

### Q32. How do you troubleshoot an Istio gateway returning 404?
**Say:** "I confirm the DNS target and load balancer first, then inspect the HTTP Host header and TLS SNI. Next I verify the Gateway server hosts and ports, the VirtualService `gateways` and `hosts` bindings, and the route destination. A 404 is often a host or route mismatch rather than an unhealthy backend. I use gateway access logs and `proxy-config routes` to confirm what Envoy loaded."

### Q33. How would you distinguish 403, 404, 503 and 504 in a mesh?
**Say:** "403 often means authorization denied, 404 may mean no matching route or an application-generated not-found response, 503 often means unavailable upstream or connection problems, and 504 indicates a gateway/upstream timeout. I confirm which hop generated the status using Envoy response flags, access logs and request tracing before choosing a fix."

### Q34. What is an egress gateway and why would you use it?
**Say:** "An egress gateway centralizes outbound traffic for inspection, logging or controlled connectivity to external services. It can simplify enterprise allowlisting and auditing. But a gateway route alone does not force every workload through it; I pair mesh routing with network controls that prevent bypass."

### Q35. How do you handle an Istio certificate rotation incident?
**Say:** "I check whether failures affect all services or a subset, inspect proxy certificate expiry and trust chain, check istiod/CA health and whether affected proxies are connected to the control plane. I look for clock skew, root CA changes and SDS errors. I avoid blindly restarting every workload; I recover certificate distribution safely and validate mTLS handshakes."

### Q36. How do you monitor the health of a service mesh?
**Say:** "I monitor the control plane, gateway and workloads separately. For istiod I check readiness, errors and proxy sync status. For gateways I monitor traffic, latency, 5xx, saturation and replica availability. For workloads I track request rate, error rate, latency, TCP connection failures, certificate health and application-level SLOs. I correlate these with deployments and configuration changes."

### Q37. Can Istio replace Kubernetes NetworkPolicy?
**Say:** "No. Istio AuthorizationPolicy controls traffic at the mesh proxy, including workload identity and L7 attributes when available. Kubernetes NetworkPolicy controls network connectivity at the CNI layer. For defense in depth, I use both, especially to prevent traffic bypassing the mesh."

### Q38. How do you handle traffic from a non-meshed workload to a STRICT mTLS service?
**Say:** "I first confirm whether the caller can be enrolled in the mesh. If not, I design a controlled entry point such as a gateway or an explicitly approved exception, rather than weakening the whole namespace. I validate the security impact and test the allowed path."

### Q39. What are the most common causes of unexpected latency after enabling Istio?
**Say:** "I compare before-and-after p95/p99 latency, then check proxy CPU/memory throttling, connection reuse, TLS handshake frequency, retry amplification, upstream pool limits, telemetry overhead and actual backend latency. I use distributed tracing to identify the slow hop, and I tune only the component responsible."

### Q40. How do you prevent a canary deployment from impacting production?
**Say:** "I use readiness probes, minimum healthy replicas, a small initial weight, error-budget/SLO checks and a clear rollback trigger. I verify the subset labels and actual endpoints before shifting traffic. For stateful changes, I make sure database schema compatibility and backward compatibility are addressed. Routing rollback cannot undo a destructive data migration."

### Q41. Describe a realistic incident response example involving Istio 503s.
**Practice scenario, adapt to a real incident:** "After a deployment, a subset of API requests started returning 503. I checked the ingress and source-side Envoy access logs and found upstream-unavailable indicators. Kubernetes showed the new-version pods weren't Ready, so the subset had no healthy endpoints. I routed traffic back to the stable version, worked with developers to fix the readiness failure, and only resumed canary traffic after validation. The preventive action was to add endpoint-readiness checks before weight changes."

### Q42. What would you do if Envoy is out of sync with istiod?
**Say:** "I use `istioctl proxy-status` to identify stale or rejected configuration. Then I inspect istiod logs, proxy logs, rejected xDS resources, networking and resource pressure. I validate the manifests with `istioctl analyze`. If the issue is isolated and understood, I may restart an affected workload safely, but only after checking whether the root cause is control-plane-wide."

### Q43. How do you safely expose a private AKS application?
**Say:** "I choose an internal load balancer or private ingress, map private DNS, terminate TLS with an approved certificate and restrict source connectivity through network controls. If Istio is used, I configure the gateway and route rules and validate backend mTLS. I test from an authorized network and confirm it is not exposed publicly."

### Q44. How do you explain Istio's limitations to an interviewer?
**Say:** "Istio is powerful, but it adds control-plane, proxy, resource and upgrade complexity. Not every workload needs a mesh. A mesh also does not automatically fix bad application timeouts, database bottlenecks or missing access controls. I assess whether the security, traffic and observability benefits justify the operational cost."

## 6. Fast troubleshooting checklist

1. **Impact:** Which host, service, namespace, release and time window? Any recent changes?
2. **Ingress:** DNS, Azure LB, gateway Service/pods, host/SNI, Gateway/VirtualService match.
3. **Kubernetes:** Pods Ready? Service ports/selectors correct? EndpointSlices populated?
4. **Mesh config:** `istioctl analyze -A`, `proxy-status`, actual Envoy routes/clusters/endpoints.
5. **Security:** Sidecar injection, PeerAuthentication, AuthorizationPolicy, DestinationRule TLS mode, certificate health.
6. **Application:** Logs, health probes, dependencies, DB latency, CPU/memory and restarts.
7. **Recovery:** Roll back route/deployment/config safely; confirm user-facing health.
8. **Prevention:** RCA, alerts, deployment checks, tested rollback and runbook update.

## 7. Strong 60-second summary for the interviewer

"My experience is mainly in Kubernetes platform operations and application traffic management. At PwC, I worked on end-to-end Istio setup for enterprise applications. I've also deployed AKS with Helm-managed Istio in sidecar mode, configured the ingress gateway, worked with service routing and performed Istio upgrades. I understand how Istiod and Envoy work together, and how to apply VirtualService, DestinationRule and security policies for traffic control. When something fails, I troubleshoot layer by layer: DNS, load balancer, gateway, Kubernetes Service and endpoints, Envoy routing, mTLS and finally the application. I also have hands-on NGINX Ingress and reverse proxy experience, so I can compare and operate both edge routing and internal service-mesh traffic."

---

**Study priority:** Be especially ready to explain a real configuration you personally deployed, the precise Helm chart sequence, how you validated sidecar injection, one routing change, one upgrade/rollback plan and one troubleshooting case. Interviewers often probe those details rather than definitions.
