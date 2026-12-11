# Infrastructure, Kafka and Big Data: Practical Interview and Operations Guide

> Scope: VMware, Linux/Windows administration, Apache Kafka architecture, Confluent comparison, a three-broker highly available Kafka cluster on Kubernetes, safe upgrades, and Airflow/Spark/Flink/HDFS/YARN. Examples are learning/reference configurations; production requires environment-specific security, storage, capacity, and recovery validation.

## 1. VMware ecosystem

VMware vSphere is a virtualization platform for running multiple isolated virtual machines (VMs) on physical hosts.

| Component | Purpose |
|---|---|
| ESXi | Type-1 hypervisor installed on physical servers; runs VMs. |
| vCenter Server | Central management of ESXi hosts, clusters, permissions, templates and lifecycle. |
| vSphere | Overall virtualization suite: ESXi plus management capabilities. |
| vMotion | Live migration of a powered-on VM between compatible hosts with shared or appropriately migrated storage. |
| Storage vMotion | Move VM virtual disks/datastores while running. |
| HA | Restart VMs on surviving hosts after host failure; **not** zero-downtime application HA. |
| DRS | Recommend/automate VM placement and balancing across cluster hosts. |
| vSAN | Software-defined storage pooling local disks across hosts. |
| NSX | Virtual networking, segmentation and network security. |
| Datastores | VM storage backed by VMFS, NFS, vSAN, etc. |
| VM snapshots | Short-lived point-in-time rollback aids; **not** backups. |
| Templates / content library | Standardized VM images and reusable deployment artifacts. |
| VMware Tools | Guest drivers and integration for better management and shutdown operations. |

**Architecture:** physical servers -> ESXi hosts -> vSphere cluster managed by vCenter -> VMs (Linux/Windows); datastores provide disks, distributed virtual switches/port groups provide networking.

**Availability example:** three ESXi hosts, shared/resilient storage, HA enabled, DRS configured, capacity reserved for one host failure. When one host dies, HA restarts affected VMs elsewhere. Application clustering is still needed for low-RTO or near-zero downtime.

**VM troubleshooting:** check vCenter alarms and tasks; ESXi host health, CPU ready and memory ballooning/swapping; datastore latency and free space; VLAN/port group, VM NIC, DNS; guest OS logs and VMware Tools; recent snapshots and changes. Avoid snapshot accumulation.

## 2. Linux vs Windows administration

| Area | Linux | Windows Server |
|---|---|---|
| Interface | Shell, SSH, systemd | PowerShell, RDP, Server Manager |
| Services | `systemctl` | `Get-Service`, `Restart-Service` |
| Logs | `journalctl`, `/var/log` | Event Viewer, `Get-WinEvent` |
| Users/identity | local users, LDAP/SSSD | local users, Active Directory |
| Permissions | POSIX mode, ACL, sudo | NTFS ACL, UAC, AD groups |
| Package management | apt/dnf | Windows Update, winget where supported |
| Networking | iproute2, ss, resolvectl | Get-NetIPConfiguration, Test-NetConnection |
| Filesystems | ext4, XFS | NTFS, ReFS |
| Automation | Bash, Ansible | PowerShell, DSC, Ansible |

### Linux quick checks

```bash
uname -a; cat /etc/os-release
uptime; free -h; df -h; lsblk
ps aux --sort=-%mem | head
systemctl status nginx
journalctl -u nginx -n 100 --no-pager
ip addr; ip route; ss -lntp
getent hosts example.com
curl -vk https://example.com
sudo dmesg -T | tail -50
```

### Windows PowerShell quick checks

```powershell
Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion
Get-Service | Where-Object Status -eq 'Stopped'
Get-WinEvent -LogName System -MaxEvents 30
Get-NetIPConfiguration
Test-NetConnection example.com -Port 443
Get-Volume
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

**Operations practice:** monitor CPU/memory/disk, patch with maintenance windows and rollback plans, use least privilege, back up and test restore, centralize logs, keep NTP synchronized, and document runbooks.

## 3. Apache Kafka architecture

Kafka is a distributed, durable event-streaming platform. Producers write records to **topics**, topics are split into ordered **partitions**, and brokers store partition logs. Consumers read by offset.

- **Producer:** sends key/value records; a key normally determines partition selection, preserving order **within** a partition.
- **Broker:** Kafka server storing partition leaders and replicas.
- **Topic/partition:** logical stream and parallel ordered append-only logs.
- **Replication factor (RF):** number of copies per partition, e.g. RF=3 across three brokers.
- **Leader/followers:** writes go to partition leader; followers replicate. In-sync replicas (ISR) track sufficiently caught-up copies.
- **Acknowledgment:** `acks=all` with `min.insync.replicas=2` protects acknowledged writes when enough replicas are available; also enable producer idempotence.
- **Consumer group:** each partition is assigned to at most one active consumer **within that group**; different groups read independently.
- **Offsets:** consumer progress, typically committed to Kafka's internal offsets topic.
- **Retention:** time/size based; compaction can preserve latest value per key. Consumption does not delete records.
- **KRaft:** Kafka metadata quorum replacing ZooKeeper in modern deployments; controller quorum manages cluster metadata.
- **Connect:** source/sink integration framework. **Streams:** Java stream-processing library. **Schema Registry:** separately deployed schema service, common in Confluent ecosystems.

**Flow:** producer -> topic partition leader -> follower replication -> consumer group -> downstream system.

**Availability example:** RF=3, `min.insync.replicas=2`, `acks=all`, idempotent producer, rack/zone awareness, three brokers on separate nodes/zones. One broker failure can be tolerated for writes if the other two replicas remain in ISR. Three Kafka brokers do **not** automatically mean three KRaft controllers: controller topology must be designed explicitly.

**Key metrics:** under-replicated/offline partitions, ISR shrink, request latency, produce/fetch errors, disk usage, controller quorum health, consumer lag, rebalance frequency, JVM/GC, network throughput.

## 6. Big data ecosystem

### Apache Airflow: orchestration

- Schedules and coordinates workflows represented as DAGs (directed acyclic graphs).
- Scheduler decides eligible tasks; executors/workers run tasks; metadata database stores task state; web UI supports visibility.
- Typical pipeline: ingest -> validate -> submit Spark job -> quality checks -> publish -> notify.
- Airflow is **not** the engine that processes large datasets; it invokes processing systems.
- Best practices: idempotent tasks, retries/backoff, sensible timeouts, secrets via backend, observability, pools and concurrency controls.

### Apache Spark: batch and unified analytics

- Distributed compute engine for SQL, DataFrames, ETL, ML and streaming micro-batches.
- **Driver** builds execution plan and schedules tasks; **executors** process partitions; cluster manager allocates resources (Kubernetes, YARN, standalone).
- Transformations are lazy; actions trigger execution; shuffle redistributes data and is expensive.
- Spark Structured Streaming can run continuous applications, commonly with micro-batch execution.
- Good for large ETL, joins, analytics and lakehouse processing. Tune partitioning, skew, memory, shuffle, checkpointing and file sizes.

### Apache Flink: stateful stream processing

- Distributed engine for low-latency event-by-event stream processing and batch workloads.
- **JobManager** coordinates jobs/checkpoints; **TaskManagers** execute parallel operators.
- Supports event time, watermarks, windows, keyed state, checkpoints and savepoints.
- Good for fraud detection, real-time enrichment, complex event processing and streaming aggregations.
- Checkpoints support fault recovery; savepoints support controlled upgrades/migrations. End-to-end exactly-once depends on sources/sinks and configuration.

### HDFS: distributed storage

- Hadoop Distributed File System stores large files as blocks across **DataNodes**.
- **NameNode** maintains filesystem namespace and block metadata; DataNodes serve blocks.
- Replication (often three copies) or erasure coding provides durability; rack awareness improves fault tolerance.
- Optimized for large sequential I/O, not low-latency small-file workloads. HA NameNodes and journal coordination are needed for production.
- Cloud object storage (S3/ADLS/GCS) is often used instead of HDFS in cloud-native architectures.

### YARN: Hadoop resource management

- **ResourceManager** allocates cluster resources; **NodeManagers** manage resources on worker nodes.
- Each application has an **ApplicationMaster** coordinating its containers/tasks.
- YARN runs Spark and other distributed frameworks; it is **not** a storage layer or data processing engine itself.
- Kubernetes can be an alternative cluster manager for Spark and Flink; YARN is common in Hadoop estates.

## 4. Apache Kafka vs Confluent Platform

| Dimension | Apache Kafka | Confluent Platform / Confluent Cloud |
|---|---|---|
| Core | Open-source Kafka broker and clients | Kafka-based commercial ecosystem and managed cloud offering |
| Deployment | Self-managed on VM, bare metal or Kubernetes | Self-managed Confluent Platform or managed Confluent Cloud |
| Operations | Team owns patching, sizing, monitoring and DR | Platform adds enterprise tooling; Cloud offloads much infrastructure operations |
| Integrations | Kafka Connect framework and community connectors | Expanded managed/enterprise connector catalog, depending on edition |
| Schemas | Optional third-party/compatible registry | Confluent Schema Registry and governance tooling |
| Processing | Kafka Streams, Connect; integrate with Flink/Spark | Additional stream processing offerings, including Flink in supported products |
| Security | TLS, SASL, ACLs and custom integrations | Additional governance/security features vary by plan/product |
| Cost | No Kafka software license fee; infrastructure/ops cost | Commercial subscriptions and/or usage charges |
| Portability | Broad Kafka API ecosystem | Kafka-compatible core, but proprietary services/features may introduce lock-in |

**Interview answer:** “Apache Kafka is the distributed event-streaming engine. Confluent packages Kafka with additional managed operations, connectors, schema/governance and enterprise capabilities. I choose based on operating effort, compliance, integration requirements and total cost.”

## 5. Three-broker HA Kafka cluster on Kubernetes (Strimzi + KRaft)

### 5.1 Design and prerequisites

**Reference topology:** 3 broker pods and **3 dedicated controller pods**, using Strimzi KafkaNodePools. Three brokers are spread across worker nodes/zones with persistent volumes; three controllers form an odd-sized metadata quorum. This is **six Kafka process pods**, not three total pods. Dedicated controllers make the roles and failure domains clear.

Requirements:
1. Kubernetes cluster with at least 3 suitable worker nodes, dynamic StorageClass, DNS and sufficient CPU/RAM/storage.
2. A Strimzi operator release compatible with your Kubernetes and desired Kafka version; check its supported-version matrix before applying YAML. The examples use the Strimzi `v1` Kafka API and KRaft node pools; CRD schema varies by operator release.
3. StorageClass with durable per-pod PVCs, ideally topology-aware and `WaitForFirstConsumer`; plan zone recovery and storage expansion.
4. Registry access for operator and Kafka images; `kubectl`, Helm, and cluster-admin permissions for initial installation.
5. NetworkPolicies, TLS/authentication, secrets, monitoring, backups and a tested recovery procedure before production.

**Important:** Three brokers + RF=3 tolerate one broker loss for correctly configured topics, but zone distribution, storage and controller quorum are equally important. Kafka replication is **not** a substitute for backups or cross-region disaster recovery.

### 5.2 Install operator

Use a vetted operator version and chart; do not blindly install latest in production.

```bash
kubectl create namespace kafka
helm repo add strimzi https://strimzi.io/charts/
helm repo update
helm search repo strimzi/strimzi-kafka-operator --versions
# Replace <PINNED_CHART_VERSION> with an approved release.
helm upgrade --install strimzi-operator strimzi/strimzi-kafka-operator \
  --namespace kafka --version <PINNED_CHART_VERSION> \
  --set watchAnyNamespace=false
kubectl -n kafka get deployments,pods
kubectl get crd | grep strimzi
```

> Verify the chart's namespace watch configuration for your pinned release. Keep cluster custom resources in the watched namespace.

### 5.3 Example manifests

Save the following as `kafka-cluster.yaml`. Replace `YOUR_STORAGE_CLASS` and `<SUPPORTED_KAFKA_VERSION>` based on the operator support matrix. Kafka version must be an actual version supported by the installed operator. Node labels and scheduling constraints are environment-dependent.

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  name: controllers
  namespace: kafka
  labels:
    strimzi.io/cluster: prod-kafka
spec:
  replicas: 3
  roles:
    - controller
  storage:
    type: persistent-claim
    size: 20Gi
    class: YOUR_STORAGE_CLASS
    deleteClaim: false
  template:
    pod:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: strimzi.io/pool-name
                    operator: In
                    values: [controllers]
              topologyKey: kubernetes.io/hostname
---
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  name: brokers
  namespace: kafka
  labels:
    strimzi.io/cluster: prod-kafka
spec:
  replicas: 3
  roles:
    - broker
  storage:
    type: persistent-claim
    size: 100Gi
    class: YOUR_STORAGE_CLASS
    deleteClaim: false
  template:
    pod:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: strimzi.io/pool-name
                    operator: In
                    values: [brokers]
              topologyKey: kubernetes.io/hostname
---
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: prod-kafka
  namespace: kafka
spec:
  kafka:
    version: <SUPPORTED_KAFKA_VERSION>
    metadataVersion: <COMPATIBLE_METADATA_VERSION>
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: false
      - name: tls
        port: 9093
        type: internal
        tls: true
    config:
      default.replication.factor: 3
      min.insync.replicas: 2
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
      auto.create.topics.enable: false
  entityOperator:
    topicOperator: {}
    userOperator: {}
---
apiVersion: kafka.strimzi.io/v1
kind: KafkaTopic
metadata:
  name: orders
  namespace: kafka
  labels:
    strimzi.io/cluster: prod-kafka
spec:
  partitions: 6
  replicas: 3
  config:
    min.insync.replicas: 2
    retention.ms: 604800000
```

**Security warning:** The plaintext listener is for isolated lab use only. In production remove it, configure TLS client authentication or SCRAM and KafkaUser ACLs, Kubernetes NetworkPolicies, and secrets management. `metadataVersion` must be a valid Kafka metadata version for the selected binary version and operator. Some Strimzi releases manage this field differently; check their CRD documentation.

**Scheduling note:** Anti-affinity above separates same-role pods by hostname, but does not enforce zone separation or separation between brokers and controllers. Add topology spread constraints, node pools, and storage topology rules for your cloud. A single zone outage must not remove two controllers or two broker replicas of the same partition.

```bash
kubectl apply -f kafka-cluster.yaml
kubectl -n kafka get kafka,kafkanodepool,kafkatopic
kubectl -n kafka get pods -o wide
kubectl -n kafka get pvc
kubectl -n kafka describe kafka prod-kafka
kubectl -n kafka logs deploy/strimzi-cluster-operator --tail=100
```

### 5.4 Test produce and consume

For a **lab with plaintext listener**:

```bash
kubectl -n kafka run kafka-producer -it --rm --restart=Never \
  --image=quay.io/strimzi/kafka:<MATCHING_IMAGE_TAG> -- \
  bin/kafka-console-producer.sh --bootstrap-server prod-kafka-kafka-bootstrap:9092 --topic orders
# Enter a few messages, then Ctrl+C.

kubectl -n kafka run kafka-consumer -it --rm --restart=Never \
  --image=quay.io/strimzi/kafka:<MATCHING_IMAGE_TAG> -- \
  bin/kafka-console-consumer.sh --bootstrap-server prod-kafka-kafka-bootstrap:9092 \
  --topic orders --from-beginning --timeout-ms 10000
```

Use an image tag matching your approved Strimzi/Kafka distribution. For production TLS/SASL listeners, provide a client properties file and certificates/credentials rather than using the plaintext example.

### 5.5 HA validation

```bash
kubectl -n kafka get pods -o wide
kubectl -n kafka get kafka prod-kafka -o yaml
kubectl -n kafka get kafkatopic orders -o yaml
kubectl -n kafka get events --sort-by=.lastTimestamp | tail -30
```

Use Kafka CLI or metrics to verify partition leader, replicas, ISR, controller quorum and consumer lag. In a controlled nonproduction test, drain one broker node and verify partition leadership transfers, producers with `acks=all` continue when two ISR remain, and the controller quorum remains healthy. **Never** drain multiple quorum members at once. Restore node and verify full ISR before the next test.

### 5.6 Production upgrade: operator, brokers and metadata

**Principle:** Kafka upgrades are version-specific. Read both Strimzi and Apache Kafka release notes and supported upgrade paths; do not skip unsupported versions. Avoid concurrent Kubernetes/node/storage upgrades.

1. **Inventory and backup:** record operator/chart version, Kafka binary version, metadata version, CRDs, KafkaNodePools, topic/user configs, PVC mappings, certificates, ACLs, and connector versions. Back up Kubernetes configuration and use a tested data recovery/replication plan. Snapshots alone may not be application-consistent.
2. **Prechecks:** cluster Ready, no offline/under-replicated partitions, ISR stable, controller quorum healthy, all PVCs bound, disk/headroom available, consumer lag normal, producers healthy, PDB/anti-affinity working.
3. **Compatibility:** identify approved target operator, Kafka version and metadata version; review API/CRD changes and client compatibility. Check whether intermediate versions or a separate metadata bump are required.
4. **Upgrade operator first** to the approved compatible release, including CRDs according to that release's Helm instructions. Watch reconciliation. Operator upgrades can themselves trigger reconciliation; read release notes carefully.
5. **Upgrade Kafka binaries:** change `spec.kafka.version` in the Kafka CR and apply. Let Strimzi roll one broker/controller at a time as designed; watch readiness, quorum and ISR. Do not manually delete several pods together.
6. **Verify before metadata upgrade:** check produce/consume, transactions if used, topic health, latency, consumer lag, and controller status. Keep metadata at the old compatible level until the rollback window is closed, if supported by that version path.
7. **Finalize metadata version** only after validation and compatibility approval. This can remove downgrade options. Some operator/Kafka combinations update metadata automatically; follow the version-specific process.
8. **Postchecks:** run functional tests, review logs/alerts, verify all partitions have full ISR, record versions and close change only after observation.

**Illustrative commands (substitute real approved versions):**

```bash
helm -n kafka list
kubectl -n kafka get kafka prod-kafka -o yaml > kafka-before-upgrade.yaml
kubectl -n kafka get kafkanodepool,kafkatopic,kafkauser -o yaml > kafka-resources-before.yaml
kubectl -n kafka get pods,pvc -o wide
kubectl -n kafka describe kafka prod-kafka
# Check release-specific CRD upgrade requirements BEFORE Helm upgrade.
helm upgrade strimzi-operator strimzi/strimzi-kafka-operator \
  -n kafka --version <APPROVED_TARGET_CHART_VERSION>
kubectl -n kafka rollout status deployment/strimzi-cluster-operator --timeout=10m
# Edit Kafka CR to a supported target version; retain compatible metadata level.
kubectl -n kafka edit kafka prod-kafka
kubectl -n kafka get pods -w
kubectl -n kafka describe kafka prod-kafka
```

**Rollback:** before metadata finalization, an older binary may be possible only if explicitly supported by the version path. Once metadata/protocol changes are finalized, downgrade may be impossible; restore from tested backups or fail over to a healthy replicated cluster instead. Never assume `helm rollback` downgrades Kafka data safely.

**Common failure checks:**
- Pod Pending: insufficient nodes, anti-affinity, PVC provisioning or topology conflict.
- CrashLoopBackOff: image, JVM memory, storage permissions, incompatible config/version.
- Under-replicated partitions: broker offline, disk saturation, network or follower lag.
- Producer `NOT_ENOUGH_REPLICAS`: ISR below configured minimum; stabilize replicas, do not lower durability settings as a first response.
- Controller quorum loss: check controller pods, persistent storage and network; do not blindly replace quorum data.
- Slow consumers: inspect lag by group/partition, rebalance churn, processing throughput and downstream dependencies.



### How the tools work together

**Batch analytics:** source databases/files -> Kafka or object storage/HDFS -> Airflow triggers Spark -> Spark runs on Kubernetes or YARN -> output to data lake/warehouse -> BI dashboards.

**Real-time analytics:** application events -> Kafka topics -> Flink consumes and processes with checkpoints -> sink to database/lake/warehouse -> dashboards/alerts. Airflow may orchestrate deployment/backfills, but should not be the per-event processor.

| Tool | Main job | Stateful? | Typical latency |
|---|---|---|---|
| Kafka | Durable event transport/log | Yes, retained logs | Milliseconds to seconds |
| Airflow | Workflow orchestration | Task metadata | Scheduled/minutes+ |
| Spark | Distributed data processing | During jobs/checkpoints | Seconds to hours; streaming often sub-second to seconds depending on setup |
| Flink | Continuous stream processing | Yes, checkpointed operator state | Milliseconds to seconds |
| HDFS | Distributed file storage | Persistent blocks | Storage, not processing |
| YARN | Cluster resource scheduling | Resource/application state | Scheduling, not processing |

## 7. Interview-ready answers

**Q: What is the difference between vMotion and VMware HA?**  
A: “vMotion live-migrates a running VM during planned operations. VMware HA restarts VMs on surviving hosts after a host failure, so there is recovery time.”

**Q: How do you achieve Kafka HA?**  
A: “I spread three brokers across failure domains, use replication factor three, minimum ISR two, producers with `acks=all` and idempotence, and a healthy three-member KRaft controller quorum. I monitor ISR, lag and disk and test one-node failures.”

**Q: Why use Strimzi on Kubernetes?**  
A: “Strimzi provides an operator to declaratively manage Kafka brokers, node pools, topics, users and rolling operations. Kubernetes provides scheduling and storage integration, but I still design replication, zones, security and disaster recovery.”

**Q: Spark vs Flink?**  
A: “Spark is strong for large-scale ETL, SQL and batch analytics, and supports streaming. Flink is particularly strong for continuous stateful event-time processing with low latency.”

**Q: Airflow vs Kafka?**  
A: “Airflow orchestrates workflows and dependencies; Kafka transports and retains event streams. They solve different problems and often work together.”

**Q: HDFS vs YARN?**  
A: “HDFS stores distributed files. YARN schedules compute resources for applications such as Spark.”

**Q: How would you upgrade Kafka without downtime?**  
A: “First verify quorum, ISR, client compatibility and backups. Upgrade the operator and brokers in the documented order with controlled rolling restarts, verify produce/consume and metrics after each stage, and finalize metadata only after the rollback window.”

## 8. Official documentation

- [VMware vSphere documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Kafka operations](https://kafka.apache.org/documentation/#operations)
- [Strimzi documentation](https://strimzi.io/documentation/)
- [Strimzi Helm chart](https://strimzi.io/docs/operators/latest/deploying.html)
- [Confluent documentation](https://docs.confluent.io/)
- [Apache Airflow documentation](https://airflow.apache.org/docs/)
- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
- [Apache Flink documentation](https://nightlies.apache.org/flink/flink-docs-stable/)
- [Apache Hadoop HDFS](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [Apache Hadoop YARN](https://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/YARN.html)

**Version caution:** Kafka, Strimzi and Kubernetes compatibility changes across releases. Confirm supported CRD fields, Kafka versions, metadata-version semantics and upgrade sequence in the exact documentation for your pinned release before using the sample manifests.
