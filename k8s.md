# Kubernetes Interview Questions and Answers (DevOps / SRE)

Short, spoken-style answers with practical examples and copy-ready YAML.

## 1. Deployment vs StatefulSet vs DaemonSet

**Q: What is a Deployment?**  
**Answer:** A Deployment manages stateless applications. Pods are interchangeable, get generated names, and support rolling updates and rollback. I use it for APIs, NGINX, and frontend services.

**Q: What is a StatefulSet?**  
**Answer:** A StatefulSet manages applications that need stable pod identity, ordered deployment, and usually separate persistent storage per replica. I would use it for databases or clustered brokers when their operators require it. Pods are named `mysql-0`, `mysql-1` and can have individual PVCs. It does not automatically replicate database data.

**Q: What is a DaemonSet?**  
**Answer:** A DaemonSet runs a pod on every eligible node, or a selected subset. It is ideal for node-level agents like Fluent Bit, monitoring exporters, and CNI components.

| Feature | Deployment | StatefulSet | DaemonSet |
|---|---|---|---|
| Typical workload | Stateless app | Stateful app | Node agent |
| Pod identity | Replaceable | Stable ordinal/name | Tied to eligible nodes |
| Scaling | Replica count | Replica count | Node eligibility/count |
| Storage | Shared or separate as configured | `volumeClaimTemplates` commonly used | Often hostPath/node access |
| Update | RollingUpdate/Recreate | RollingUpdate/OnDelete | RollingUpdate/OnDelete |

**Deployment example:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels: {app: nginx}
  template:
    metadata:
      labels: {app: nginx}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**StatefulSet example (requires a headless Service named `mysql` and a suitable StorageClass):**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 2
  selector:
    matchLabels: {app: mysql}
  template:
    metadata:
      labels: {app: mysql}
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef: {name: mysql-secret, key: root-password}
          volumeMounts:
            - {name: data, mountPath: /var/lib/mysql}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: {storage: 10Gi}
```
> Interview note: This illustrates StatefulSet storage, not a production-ready replicated MySQL cluster. Each replica needs proper database configuration.

**DaemonSet example:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels: {app: node-agent}
  template:
    metadata:
      labels: {app: node-agent}
    spec:
      containers:
        - name: agent
          image: fluent/fluent-bit:3.2
```

## 2. PV, PVC, StorageClass, and Dynamic Provisioning

**Q: What is PV?**  
**Answer:** A PersistentVolume is a cluster storage resource, provisioned manually or dynamically, with a lifecycle independent of a particular pod.

**Q: What is PVC?**  
**Answer:** A PersistentVolumeClaim is the application's request for storage size, access mode, and optionally StorageClass. Kubernetes binds it to a suitable PV.

**Q: What is dynamic provisioning?**  
**Answer:** When I create a PVC referencing a StorageClass, the CSI provisioner automatically creates backing storage and a PV, then binds the PVC. In AKS, I commonly use Azure Disk for single-node block storage and Azure Files when shared file storage is needed.

**Q: What are PVC access modes?**
- **ReadWriteOnce (RWO):** Read/write mount by one node; multiple pods on that same node may use it.
- **ReadOnlyMany (ROX):** Read-only mounts by multiple nodes.
- **ReadWriteMany (RWX):** Read/write mounts by multiple nodes, if supported by the storage driver.
- **ReadWriteOncePod (RWOP):** Read/write mount by only one pod cluster-wide; supported for compatible CSI volumes.

**Q: What are volume modes?**
- `Filesystem` (default): Mounts as a filesystem.
- `Block`: Exposes a raw block device.

**Q: What are reclaim policies?**
- `Delete`: Deleting the PVC typically removes the dynamically provisioned PV and backing storage.
- `Retain`: Preserves the PV/backing storage for manual recovery and cleanup.

**Q: What is volume binding mode?**
- `Immediate`: Provisions/binds when the PVC is created.
- `WaitForFirstConsumer`: Waits for a consuming pod to be scheduled, useful for zone-aware disks.

**Dynamic PVC example (replace StorageClass with one present in your cluster):**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: managed-csi
  resources:
    requests:
      storage: 10Gi
```

**Pod mounting the PVC:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
spec:
  containers:
    - name: busybox
      image: busybox:1.36
      command: ["sh", "-c", "echo ready > /data/status; sleep 3600"]
      volumeMounts:
        - {name: data, mountPath: /data}
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
```

**Troubleshooting:**
```bash
kubectl get sc
kubectl get pv,pvc -A
kubectl describe pvc app-data
kubectl describe pod storage-test
kubectl get events --sort-by=.lastTimestamp
```

**Q: Why is a PVC Pending?**  
**Answer:** I check the StorageClass, CSI driver, capacity/quota, topology, access mode compatibility, and PVC events. With `WaitForFirstConsumer`, Pending can be normal until a pod uses it.

## 3. ConfigMap and automatic rollout when values change

**Q: What is a ConfigMap?**  
**Answer:** A ConfigMap stores non-sensitive application configuration separately from container images, such as URLs, feature flags, and application config files. Passwords and tokens belong in Secrets or an external secret manager.

**Q: How can ConfigMaps be consumed?**
1. **Environment variables:** `env` or `envFrom`; existing containers do not see changes until restarted.
2. **Mounted volume files:** Kubelet updates projected files eventually; the application must reload them. `subPath` mounts do not receive automatic updates.
3. **Command arguments:** Can reference environment variables initialized at container startup.

**Q: Does updating a ConfigMap restart a Deployment automatically?**  
**Answer:** No. Kubernetes does not automatically roll out a Deployment when its referenced ConfigMap changes. I either trigger a rollout in the pipeline, use a checksum annotation in Helm, or use a controller such as Stakater Reloader.

**ConfigMap example:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: info
  APP_MODE: production
```

**Deployment environment reference (inside a container spec):**
```yaml
envFrom:
  - configMapRef:
      name: app-config
```

**Option A: Restart after updating ConfigMap:**
```bash
kubectl apply -f configmap.yaml
kubectl rollout restart deployment/my-app
kubectl rollout status deployment/my-app
```

**Option B: Helm checksum annotation (inside Deployment `spec.template.metadata.annotations`):**
```yaml
checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```
Helm renders a new pod-template checksum when the ConfigMap template changes, so a Helm upgrade triggers a rolling update. Ensure the template path matches the chart.

**Option C: Reloader (only if installed and configured):**
```yaml
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```
Put this annotation on the Deployment metadata. The controller watches changes and triggers rollout; this is not built-in Kubernetes functionality.

**Q: ConfigMap vs Secret?**  
**Answer:** ConfigMaps are for non-sensitive settings. Secrets are for sensitive data, but base64 encoding is not encryption. In production I use RBAC, encryption at rest, and preferably an external secrets integration.

## 4. Ingress, NGINX, and Kong

**Q: What is Ingress?**  
**Answer:** Ingress is a Kubernetes API resource for HTTP/HTTPS routing by hostname and path. An Ingress controller implements those rules. Without a controller, an Ingress object alone does not route traffic.

**Q: NGINX vs Kong?**  
**Answer:** Both can route Kubernetes ingress traffic. NGINX-based controllers focus on reverse-proxy ingress and load balancing. Kong Ingress Controller configures Kong Gateway and is often used when API gateway policies such as authentication, rate limiting, and plugins are required. Annotations and CRDs differ by controller.

**Important:** Community `ingress-nginx`, F5 NGINX Ingress Controller, and Kong have different annotations. The examples below use **community ingress-nginx** annotations. Check the controller/version documentation before production use.

**NGINX Ingress example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

### 10 useful community ingress-nginx annotations

| Annotation | Short purpose / example value |
|---|---|
| `nginx.ingress.kubernetes.io/proxy-body-size: "10m"` | Maximum request body size |
| `nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"` | Upstream connection timeout, seconds |
| `nginx.ingress.kubernetes.io/proxy-read-timeout: "60"` | Upstream response read timeout, seconds |
| `nginx.ingress.kubernetes.io/proxy-send-timeout: "60"` | Upstream send timeout, seconds |
| `nginx.ingress.kubernetes.io/ssl-redirect: "true"` | Redirect HTTP to HTTPS when TLS is configured |
| `nginx.ingress.kubernetes.io/force-ssl-redirect: "true"` | Force HTTPS redirect even without a TLS block |
| `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"` | Use HTTPS from controller to backend |
| `nginx.ingress.kubernetes.io/affinity: "cookie"` | Enable cookie-based session affinity |
| `nginx.ingress.kubernetes.io/rewrite-target: "/$2"` | Rewrite path; requires compatible regex capture groups |
| `nginx.ingress.kubernetes.io/limit-rps: "10"` | Limit requests per second per client IP, per controller replica |

**Rewrite example (use together):**
```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: api-service
                port:
                  number: 80
```

**Kong Ingress example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kong-web
  annotations:
    konghq.com/strip-path: "true"
spec:
  ingressClassName: kong
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
```
Kong-specific options commonly include `konghq.com/strip-path`, `konghq.com/methods`, and `konghq.com/plugins` (plugin resources must exist). Do not copy `nginx.ingress.kubernetes.io/*` annotations to Kong and expect them to work.

**Q: What is the traffic flow?**  
**Answer:** Client → cloud load balancer → ingress controller/gateway → Kubernetes Service → application Pod. TLS can terminate at the ingress, with optional re-encryption upstream.

**Ingress troubleshooting:**
```bash
kubectl get ingress,ingressclass -A
kubectl describe ingress web-ingress
kubectl get svc,endpointslices -A
kubectl get pods -A | grep -E 'ingress|kong'
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=100
curl -vk --resolve app.example.com:443:INGRESS_IP https://app.example.com/
```
Replace the namespace/deployment and `INGRESS_IP` with actual values.

## 5. Other common Kubernetes interview questions

**Q: Pod vs container?**  
**Answer:** A Pod is Kubernetes' smallest deployable unit. It can contain one or more containers sharing network namespace and volumes.

**Q: Service types?**  
**Answer:** `ClusterIP` exposes internally, `NodePort` exposes a port on nodes, `LoadBalancer` integrates with a cloud/external load balancer, and `ExternalName` maps a Service DNS name to another DNS name.

**Q: Liveness vs readiness vs startup probe?**  
**Answer:** Liveness restarts unhealthy containers, readiness controls whether pods receive Service traffic, and startup gives slow-starting apps time before liveness/readiness checks run.

**Q: Requests vs limits?**  
**Answer:** Requests guide scheduling and reserve capacity for accounting; limits cap resource usage. CPU limits can throttle; memory limits can lead to OOM kills.

**Q: HPA vs Cluster Autoscaler?**  
**Answer:** HPA scales pod replicas based on metrics. Cluster Autoscaler scales nodes when pods cannot be scheduled or nodes can be removed safely.

**Q: What are taints and tolerations?**  
**Answer:** Taints repel pods from nodes; tolerations let matching pods be considered for scheduling. Node selectors or affinity are used to attract workloads to intended nodes.

**Q: How do you troubleshoot CrashLoopBackOff?**  
**Answer:** I check `kubectl describe pod`, current and `--previous` logs, events, exit codes, probes, config, secrets, and dependencies before changing anything.

**Q: How do you troubleshoot Pending pods?**  
**Answer:** I inspect events for CPU/memory shortage, node selectors, taints, affinity, PVC binding, and quota issues.

**Q: How do you roll back a failed Deployment?**  
**Answer:** I check rollout history and run `kubectl rollout undo deployment/<name>`, then validate rollout status and application health. For GitOps, I also revert the desired state in Git.

**Q: How do you deploy safely in production?**  
**Answer:** I use rolling updates, readiness probes, resource requests, PodDisruptionBudgets where appropriate, monitoring, controlled change windows, and a rollback plan. With Helm/FluxCD, Git remains the source of truth.

**Useful commands:**
```bash
kubectl get pods -A -o wide
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE --previous
kubectl top pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl rollout status deployment/APP -n NAMESPACE
kubectl rollout history deployment/APP -n NAMESPACE
kubectl rollout undo deployment/APP -n NAMESPACE
```

## Interview closing example

> In my AKS work, I mainly use Deployments for application services, PVCs with CSI StorageClasses for persistent data, ConfigMaps for non-sensitive configuration, and NGINX ingress for external routing. During incidents I check pod events, logs, probes, Service endpoints, storage bindings, and ingress configuration. For configuration changes I trigger controlled rollouts and validate application health after deployment.
