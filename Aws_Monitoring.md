# AWS Enterprise Monitoring and Observability: Interview Notes

> **Interview positioning:** I explain observability as an enterprise operating model across accounts, not a list of tools. I want to detect impact quickly, correlate infrastructure, application, network and security signals, and preserve evidence for incident investigation.

## 1. Strong 60-second interview answer

> In an enterprise AWS environment, I would implement a central observability model using a dedicated monitoring account and CloudWatch cross-account observability. Workload accounts still own their application telemetry, while the monitoring account provides dashboards, cross-account investigation and operational visibility.
>
> For EC2, I use native EC2 metrics plus the CloudWatch Agent for memory, disk, process metrics and OS or application logs. Systems Manager Agent supports remote management and consistent agent rollout. For EKS on EC2 nodes, I use the Amazon CloudWatch Observability add-on, which deploys the CloudWatch Agent for Container Insights and Fluent Bit for container logs. For critical services I add OpenTelemetry instrumentation and distributed tracing.
>
> I monitor ALB error rates, latency and unhealthy targets, RDS performance, queue backlogs, pod restarts and node pressure, along with API availability using CloudWatch Synthetics. CloudWatch alarms and EventBridge route actionable events to SNS and the incident-management platform. CloudTrail, Config, GuardDuty, Security Hub, VPC Flow Logs and Network Firewall logs provide audit, compliance, threat and network visibility.
>
> For example, if the policy requires seven days of searchable logs and retrieval of logs aged seven to fifteen days, I set CloudWatch Logs retention to seven days and continuously stream a copy to an S3 archive. I retain the S3 copy for fifteen days from ingestion and retrieve older logs from S3 using CLI or Athena. I monitor the delivery pipeline so an archival failure does not go unnoticed.

---

## 2. Enterprise multi-account architecture

```text
AWS Organizations
  |-- Development account: EC2 / EKS / RDS / ALB
  |-- QA account:          ECS / Lambda / API Gateway
  |-- Production account:  EKS / EC2 / RDS / SQS / ALB
  |          |
  |          +-- Native metrics + CloudWatch Agent / Fluent Bit / OTel
  |          +-- CloudWatch Logs, Metrics, Traces, Alarms
  |          +-- CloudWatch Logs subscription -> central log delivery
  |
  |-- Monitoring account
  |     +-- CloudWatch cross-account observability (OAM)
  |     +-- Dashboards / Logs Insights / Application Signals
  |     +-- Managed Grafana (optional)
  |     +-- Incident routing: Alarms -> SNS / EventBridge -> on-call
  |
  |-- Log Archive account
  |     +-- Firehose -> encrypted S3 prefixes by account/region/app/date
  |     +-- S3 lifecycle / access controls / Athena / Glue
  |
  +-- Security account
        +-- Security Hub / GuardDuty / Config / CloudTrail findings
```

**Design principles:**

1. Use CloudWatch cross-account observability for shared visibility; it does **not** automatically move all logs into the monitoring account.
2. Use a separate log-delivery and S3 archive design when actual centralized copies are required.
3. Keep security/audit log retention independent from short-lived application log retention.
4. Use IAM least privilege, KMS encryption, tagging, log-group naming standards and service ownership metadata.
5. Alert on **symptoms and customer impact** as well as resource utilization. Avoid flooding the on-call team with non-actionable alerts.

---

## 3. AWS monitoring services at a glance

| Need | AWS service / integration | Practical example |
|---|---|---|
| Infrastructure metrics | CloudWatch Metrics | EC2 CPU, RDS connections, ALB target health |
| OS and application logs | CloudWatch Logs | Linux syslog, Windows events, container stdout |
| Alerts | CloudWatch Alarms, SNS, EventBridge | 5xx rate or high queue age |
| Dashboards and search | CloudWatch Dashboards, Logs Insights | Service health and incident log searches |
| EKS/ECS visibility | Container Insights | Node, pod, container, task metrics |
| Application health / SLO | Application Signals | Service latency, error rate, dependency map |
| Distributed tracing | OpenTelemetry, X-Ray / CloudWatch tracing | API -> service -> database |
| Proactive checks | CloudWatch Synthetics | Login journey or API probe |
| Real-user experience | CloudWatch RUM | Browser page-load latency and JS errors |
| Prometheus metrics | Amazon Managed Service for Prometheus | Kubernetes custom metrics |
| Visualization | Amazon Managed Grafana | Cross-source dashboards |
| Audit | CloudTrail | Who changed an IAM policy? |
| Configuration compliance | AWS Config | Public security group or missing encryption |
| Threat and posture | GuardDuty, Security Hub | Suspicious behavior and findings |
| Network | VPC/TGW Flow Logs, Network Firewall logs | Rejects, route-path and firewall investigation |
| Historical archive | S3, Athena, Glue | Retrieve and query older log batches |
| Service health | AWS Health | AWS account/service-impact events |

**Important:** Managed AWS services typically publish basic metrics without installing agents. OS-level memory, filesystem and custom application telemetry need additional instrumentation or collection.

---

## 4. Real-world agents: exactly what runs where?

### 4.1 EC2 Linux and Windows

| Agent / component | Install? | What it does | Typical deployment |
|---|---|---|---|
| **CloudWatch Agent** | Yes, for OS memory/disk/process and file logs | Sends host metrics and selected log files; can receive OTel telemetry | Systems Manager State Manager / Distributor, AMI or bootstrap |
| **SSM Agent** | Yes, for Systems Manager features | Run Command, Session Manager, Patch Manager and agent configuration management | Preinstalled on supported AMIs or installed via bootstrap |
| **OpenTelemetry SDK / Collector** | Optional for instrumented apps | Traces, application metrics, structured telemetry | Application SDK and/or collector service |
| **Fluent Bit** | Optional, not usually needed for ordinary EC2 file logs if CloudWatch Agent covers them | Lightweight log routing, parsing, buffering and multiple destinations | Host service or container |
| **Prometheus node_exporter** | Optional if using Prometheus | Linux host metrics for Prometheus scraping | systemd service |
| **Windows Event Log integration** | Configure in CloudWatch Agent | Windows System, Application and Security events | CloudWatch Agent configuration |

**Spoken answer:**

> On EC2, I normally run the CloudWatch Agent and SSM Agent. SSM manages the machine and helps roll out configuration; the CloudWatch Agent collects memory, disk, process and application telemetry. I would add OpenTelemetry for application tracing. I would not install Fluent Bit on every EC2 host unless we need its specific parsing or log-routing features, because that can duplicate the CloudWatch Agent's log collection.

**Example Linux checks:**

```bash
sudo systemctl status amazon-cloudwatch-agent
sudo systemctl status amazon-ssm-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
sudo journalctl -u amazon-cloudwatch-agent -n 100 --no-pager
```

**Typical EC2 alert signals:**

- EC2 status checks failed, CPU saturation, network anomalies
- Memory utilization, disk percent used, inode capacity and disk I/O latency
- NGINX or application process stopped
- Authentication failures and unusual error spikes
- HTTP error rate, p95 latency and availability checks

### 4.2 EKS with EC2 worker nodes

| Component | How it runs | Purpose | Required? |
|---|---|---|---|
| **CloudWatch Agent** | Usually DaemonSet, managed by CloudWatch Observability EKS add-on / Helm | Container Insights node, pod and container metrics; supported telemetry collection | Recommended for CloudWatch-native monitoring |
| **Fluent Bit** | DaemonSet, managed by add-on / Helm | Tails container logs and forwards to CloudWatch Logs | Recommended for container log collection |
| **OpenTelemetry Collector** | DaemonSet, Deployment or gateway depending on design | Collects and exports app metrics, traces and logs | Optional, for richer observability |
| **OpenTelemetry SDK / auto-instrumentation** | In application process or via supported instrumentation | Request spans, latency and dependency tracing | For critical APIs |
| **Prometheus exporters / ServiceMonitor** | Application/exporter pods | Custom app, JVM, NGINX, Kafka or database metrics | Optional for Prometheus architecture |
| **kube-state-metrics** | Deployment | Desired vs actual Kubernetes object state | Optional, commonly used with Prometheus |
| **node-exporter** | DaemonSet | Host metrics for Prometheus | Optional; avoid duplicating existing collection |
| **EKS control-plane logs** | AWS-managed log delivery after enabling log types | API server, audit, authenticator, controller manager and scheduler logs | Enable as required; not a node agent |

**Important distinction:** Fluent Bit collects **logs**. CloudWatch Agent / Container Insights collects **metrics**. OpenTelemetry instruments **application traces and metrics**. These are complementary, but check the installed add-on version and avoid deploying duplicate agents.

**Example verification:**

```bash
aws eks describe-addon \
  --cluster-name my-prod-eks \
  --addon-name amazon-cloudwatch-observability \
  --query 'addon.{status:status,version:addonVersion}'

kubectl get daemonsets -A | grep -Ei 'cloudwatch|fluent|otel|prometheus'
kubectl get pods -A | grep -Ei 'cloudwatch|fluent|otel|prometheus'
kubectl get pods -n amazon-cloudwatch -o wide
kubectl logs -n amazon-cloudwatch daemonset/fluent-bit --tail=100
```

> Pod/DaemonSet names and namespaces vary by installation and add-on version. Discover the actual resource names before running `kubectl logs`.

**Spoken answer:**

> For EKS on EC2, my CloudWatch-native baseline is the Observability add-on. It deploys CloudWatch Agent and Fluent Bit, so I get container metrics and logs. I monitor node readiness, CPU and memory pressure, pod restarts, OOMKills, pending pods, deployment replicas, HPA behavior, API latency and 5xx errors. For business-critical APIs, I add OpenTelemetry traces and service-level objectives. I also enable the relevant EKS control-plane logs.

### 4.3 EKS Fargate, ECS and Lambda

| Workload | Practical monitoring design |
|---|---|
| **EKS Fargate** | No host DaemonSets on Fargate pods; use supported Fargate log router/Fluent Bit configuration and application instrumentation. Confirm supported metrics and telemetry path. |
| **ECS on EC2** | ECS metrics and Container Insights, `awslogs` or FireLens; optional OTel sidecar/collector. EC2 hosts can run CloudWatch Agent if needed. |
| **ECS Fargate** | Native task metrics/Container Insights, `awslogs` or FireLens for logs, OTel SDK or supported collector sidecar. No host-agent installation. |
| **Lambda** | Native invocations, errors, duration, throttles and logs; optional OTel instrumentation, application metrics and tracing. |

---

## 5. What I monitor by AWS service

| Service | Metrics / symptoms | Logs / additional visibility |
|---|---|---|
| EC2 | CPU, status checks, memory, disk, network, process | OS, application, authentication logs |
| EKS | Node pressure/readiness, restarts, OOM, replicas, pod CPU/memory | Container logs, EKS control-plane logs, traces |
| ECS / Fargate | Running vs desired tasks, CPU, memory, task failures | `awslogs`, FireLens, application traces |
| RDS / Aurora | CPU, connections, free storage, IOPS, latency, replica lag | Engine logs, Enhanced Monitoring, Performance Insights/Database Insights as supported |
| ALB | RequestCount, 4xx/5xx, TargetResponseTime, unhealthy hosts | Access logs in S3, target health reason |
| NLB | Active flows, processed bytes, target health, TLS errors | Access logs for supported TLS listeners, CloudWatch |
| API Gateway | 4xx/5xx, latency, integration latency, request count | Access/execution logs as supported |
| Lambda | Errors, duration, throttles, concurrency | Function logs and traces |
| S3 | Storage, request metrics if enabled, replication issues | CloudTrail data events, access logs |
| SQS | Visible messages, oldest message age, DLQ depth | Producer/consumer application logs |
| SNS | Published, delivered, failed notifications | Delivery status logging where configured |
| Network | Rejects, connection issues, NAT errors, firewall drops | VPC Flow Logs, TGW Flow Logs, firewall logs |
| Security | Findings, suspicious API activity, config drift | GuardDuty, Security Hub, CloudTrail, Config |

---

## 6. Application observability, APM and availability

### Application performance

> I monitor the golden signals: latency, traffic, errors and saturation. I use CloudWatch Application Signals for service performance and SLOs, OpenTelemetry for instrumentation, and distributed traces to find the slow dependency. I correlate traces with application logs and infrastructure metrics before changing configuration.

**Example investigation: API p95 latency rises from 300 ms to 4 seconds**

1. Check ALB/API Gateway request and latency trends.
2. Check Application Signals for the affected service and SLO burn.
3. Inspect traces: API -> internal service -> RDS/Redis/external dependency.
4. Filter logs by `trace_id`, request ID and deployment version.
5. Check pod CPU/memory, restarts, HPA scaling and node pressure.
6. Check RDS connections, slow queries and database latency.
7. Correlate with recent deployments, config changes or AWS Health events.
8. Apply the smallest safe remediation, verify p95/error-rate recovery and document RCA.

### Synthetic checks and real-user monitoring

| Check | Example schedule | Alarm condition |
|---|---|---|
| Public API health | Every 1 minute | Failed or unexpected HTTP response |
| Login workflow | Every 5 minutes | Login step fails |
| Order workflow | Every 5 minutes | Test transaction fails |
| Private API | Every 1 minute | VPC-connected canary fails |
| Latency | Every 1 minute | p95 or canary duration exceeds target |
| Browser experience | Continuous via RUM | JS errors or poor page performance |

**Alert flow:** `Synthetics / Metrics -> CloudWatch Alarm -> SNS or EventBridge -> incident platform / on-call`.

For synthetic journeys, use test identities and safe test transactions; do not generate real charges or customer records accidentally.

---

## 7. Log retention: seven days live, seven-to-fifteen days archived

### The requirement

- **Age 0 to <7 days:** Search directly in CloudWatch Logs Insights.
- **Age 7 to <15 days:** Retrieve from S3 archive (Athena or S3 CLI).
- **Age >=15 days:** Delete per this **sample application-log policy**.
- **Security and audit logs:** Separate retention, often much longer; never apply the 15-day application policy to mandatory audit evidence without approval.

### The correct implementation

**Do not wait until day 7 to export.** A CloudWatch Logs subscription streams a copy to S3 **when the log arrives**, before CloudWatch retention removes it. The S3 copy exists from day 0, but the operating procedure uses CloudWatch for recent logs and S3 for older ones.

```text
EC2 CloudWatch Agent / EKS Fluent Bit / ECS awslogs
                       |
                       v
                CloudWatch Logs
                       |
          +------------+-------------+
          |                          |
          v                          v
   Logs Insights                  Subscription filter
   7-day retention                   |
                                     v
                            Firehose delivery stream
                                     |
                                     v
                        S3 Log Archive account
                        Prefix: app/account/region/date
                        S3 retention: 15 days
                                     |
                            Athena / S3 CLI retrieval
```

For cross-account delivery, configure a CloudWatch Logs logical destination, appropriate resource policy, IAM role and Firehose delivery path, or another supported centralization approach. The simple same-account subscription CLI example below is **not** a complete cross-account setup.

### 7.1 Sample retention timeline

| Age of event | CloudWatch | S3 archive | How I retrieve it |
|---|---|---|---|
| 1 day | Available | Copy already present | Logs Insights |
| 6 days | Available | Copy already present | Logs Insights |
| 8 days | Expired / being deleted | Available | S3 / Athena |
| 12 days | Expired | Available | S3 / Athena |
| 14 days | Expired | Available | S3 / Athena |
| 16 days | Expired | Expired by policy | Not retrievable under this sample policy |

**Timing caveats:** CloudWatch deletion after expiry is not instantaneous. S3 lifecycle expiration is based on **S3 object creation time**, not necessarily the original event timestamp. Firehose buffers records, and late-arriving events can shift the effective age window. For a strict event-time 15-day guarantee, partition by event time and implement validated event-time retention logic with an appropriate buffer, not just a simple S3 lifecycle rule.

### 7.2 Set CloudWatch Logs retention to seven days

```bash
aws logs put-retention-policy \
  --log-group-name /aws/eks/prod/application \
  --retention-in-days 7 \
  --region ap-southeast-1

aws logs describe-log-groups \
  --log-group-name-prefix /aws/eks/prod/application \
  --query 'logGroups[].{name:logGroupName,days:retentionInDays}' \
  --region ap-southeast-1
```

> Replace the example log group and Region. If an account-level retention policy applies, it may override the log-group setting.

### 7.3 Configure continuous delivery to S3

1. Create an encrypted S3 bucket in the Log Archive account.
2. Create an Amazon Data Firehose delivery stream targeting the bucket.
3. Configure compression and, if needed, transformation to a query-friendly JSON/Parquet format.
4. Grant CloudWatch Logs permission to publish to the destination and Firehose permission to write to S3.
5. Create CloudWatch Logs subscription filters or account-level subscription policies.
6. Partition by source account, Region, environment, application and ingestion date.
7. Send test log events and verify S3 object creation and content.
8. Alarm on Firehose delivery failures, CloudWatch subscription throttling, permission errors and unexpected delivery-volume drops.

**Example subscription for a same-account Firehose stream:**

```bash
aws logs put-subscription-filter \
  --log-group-name /aws/eks/prod/application \
  --filter-name ArchiveAllEvents \
  --filter-pattern '' \
  --destination-arn arn:aws:firehose:ap-southeast-1:111122223333:deliverystream/app-log-archive \
  --role-arn arn:aws:iam::111122223333:role/CWLtoFirehoseRole \
  --region ap-southeast-1
```

This is a **template**, not a deployable cross-account command. Create the stream, role and trust/policies first. For central cross-account delivery, use the CloudWatch Logs destination ARN and its cross-account authorization configuration.

### 7.4 S3 lifecycle: delete after 15 days

For a **15-day total storage period**, use S3 Standard (or another suitable directly retrievable class) and expire objects at 15 days. Glacier transitions are usually unnecessary for such a short retention period and may introduce retrieval delays and minimum-storage charges.

**Example lifecycle JSON** (`lifecycle.json`):

```json
{
  "Rules": [
    {
      "ID": "ExpireApplicationLogsAfter15Days",
      "Status": "Enabled",
      "Filter": {"Prefix": "application-logs/"},
      "Expiration": {"Days": 15}
    }
  ]
}
```

Apply only after validating the bucket/prefix and compliance requirements:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket company-central-app-logs \
  --lifecycle-configuration file://lifecycle.json

aws s3api get-bucket-lifecycle-configuration \
  --bucket company-central-app-logs
```

**Warning:** This sample applies to current object versions in the matching prefix. If bucket versioning is enabled, configure noncurrent-version expiration and delete-marker handling as needed, or objects may remain in noncurrent versions. Object Lock, legal holds, replication and organizational policies can also affect deletion. Do not apply this rule to CloudTrail or regulated security logs.

### 7.5 Retrieve logs from the last seven days (CloudWatch)

**CloudWatch Logs Insights query:**

```sql
fields @timestamp, @message, @logStream
| filter @message like /ERROR|Exception|5[0-9][0-9]/
| sort @timestamp desc
| limit 100
```

**CLI example for a specific seven-day period:**

```bash
START=$(date -u -d '7 days ago' +%s)
END=$(date -u +%s)

aws logs start-query \
  --log-group-name /aws/eks/prod/application \
  --start-time "$START" \
  --end-time "$END" \
  --query-string 'fields @timestamp, @message | sort @timestamp desc | limit 100' \
  --region ap-southeast-1

# Use the returned queryId:
aws logs get-query-results \
  --query-id YOUR_QUERY_ID \
  --region ap-southeast-1
```

### 7.6 Retrieve logs aged seven to fifteen days (S3)

**Example archive key structure:**

```text
s3://company-central-app-logs/application-logs/
  account=111122223333/region=ap-southeast-1/
  environment=prod/application=orders/
  year=2026/month=12/day=01/part-0001.gz
```

**Option A: Locate and download the relevant object**

```bash
aws s3 ls \
  s3://company-central-app-logs/application-logs/account=111122223333/ \
  --recursive

aws s3 cp \
  s3://company-central-app-logs/application-logs/account=111122223333/region=ap-southeast-1/environment=prod/application=orders/year=2026/month=12/day=01/part-0001.gz \
  ./orders-archive.gz

gzip -dc ./orders-archive.gz | grep -i 'ERROR'
```

These are illustrative paths. Real Firehose output might be **gzip-compressed CloudWatch subscription envelopes**, not plain application lines. In that case decode/decompress/transform the envelope before searching; ideally configure Firehose decompression and transformation for JSON or Parquet at ingestion.

**Option B: Athena query over an archive table**

After defining an appropriate Glue/Athena table matching the actual S3 record format and partitions:

```sql
SELECT event_time, level, message, trace_id
FROM observability.application_logs
WHERE account_id = '111122223333'
  AND environment = 'prod'
  AND application = 'orders'
  AND event_time >= current_timestamp - interval '15' day
  AND event_time <  current_timestamp - interval '7' day
  AND level = 'ERROR'
ORDER BY event_time DESC
LIMIT 100;
```

This query assumes a **normalized table schema** with these columns. A raw Firehose gzip archive needs a matching table/SerDe or an ETL transformation first. Use partitions to avoid scanning unrelated accounts, applications and dates.

**Option C: Glacier restore (only if a different, longer-term archive policy uses Glacier)**

```bash
aws s3api restore-object \
  --bucket company-central-app-logs \
  --key application-logs/example-archived-object.gz \
  --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Standard"}}'
```

This is **not needed** for the recommended 15-day S3 Standard policy. Glacier Flexible Retrieval or Deep Archive objects must be restored before normal download, subject to storage-class rules.

### 7.7 End-to-end validation checklist

- [ ] CloudWatch log group has seven-day effective retention.
- [ ] Subscription captures **all required log events**, not only `ERROR` events.
- [ ] Firehose writes into the correct S3 account/bucket/prefix.
- [ ] Archive object contents can be decoded and queried.
- [ ] S3 lifecycle is scoped only to the application-log prefix.
- [ ] S3 expiration is set to 15 days, with versioning behavior reviewed.
- [ ] A log from day 6 is searchable in Logs Insights.
- [ ] A log from day 10 can be retrieved from S3/Athena.
- [ ] Delivery failure/throttling alarms are active.
- [ ] Security/audit logs have their own approved retention policy.

---

## 8. Important AWS retention defaults

| Telemetry | Default or standard behavior | Interview point |
|---|---|---|
| CloudWatch Logs | Generally never expire unless a retention policy is configured | Set explicit retention on each group or by account policy |
| CloudTrail Event History | 90 days of management events | Older events require an existing trail/S3 or CloudTrail Lake store |
| CloudTrail trail to S3 | S3 lifecycle / retention controls | Protect and retain independently of app logs |
| ALB access logs in S3 | S3 lifecycle controls | No CloudWatch Logs agent required |
| VPC Flow Logs in CloudWatch | Log-group retention | Separate traffic evidence from app logs |
| VPC Flow Logs in S3 | S3 lifecycle controls | Athena can query suitable formats |
| EC2 local logs | OS/app rotation policy | Forward centrally before local rotation |
| CloudWatch metrics | Retention depends on resolution | Not governed by CloudWatch Logs retention |

**CloudWatch metric resolution retention:**

- Sub-minute high-resolution datapoints: **3 hours**
- 1-minute datapoints: **15 days**
- 5-minute aggregates: **63 days**
- 1-hour aggregates: **455 days**

---

## 9. Alerting strategy and SRE operating model

### Example production alerts

| Alert | Example trigger | First action |
|---|---|---|
| API availability | Synthetic canary fails repeatedly | Validate customer impact and ALB targets |
| HTTP 5xx | Error rate exceeds SLO threshold | Check deployment, traces and backend health |
| API latency | p95 latency exceeds baseline | Inspect traces and dependencies |
| EKS pod restarts | Restart/OOM spike | Check pod events, limits and node pressure |
| EKS capacity | Pending pods or unschedulable workload | Check node groups, autoscaler and quotas |
| EC2 disk | Free disk below safe threshold | Check growth and cleanup/scale safely |
| RDS | High connections or low free storage | Check application pool and DB activity |
| SQS | Oldest message age / DLQ rising | Check consumers, failures and backlog |
| Log pipeline | Subscription/Firehose delivery failures | Restore delivery and assess archival gaps |
| Security | Critical GuardDuty/Security Hub finding | Triage identity, resource and containment |

**Operating flow:** `Detect -> Alert -> Triage -> Stabilize -> Investigate -> RCA -> Prevent recurrence`.

For alert quality, define severity, owner, runbook, deduplication, suppression/maintenance windows and escalation route. Use composite alarms or SLO-based alerting to reduce noise.

---

## 10. Real-world interview scenarios and answers

### Q1. How do you monitor 100 EC2 instances?

> I use Systems Manager to roll out the CloudWatch Agent consistently across the fleet, ideally with State Manager associations and version-controlled agent configuration. Native EC2 metrics cover CPU and instance status; the agent adds memory, filesystem, process and OS/application logs. I create dashboards grouped by application and environment, with actionable alarms for instance health, disk capacity, memory pressure and critical processes. I validate that the agents are reporting and that no instance is missing telemetry.

### Q2. What agents run on EKS nodes?

> For EKS with EC2 worker nodes, the CloudWatch Observability add-on is my baseline. It installs the CloudWatch Agent for Container Insights and Fluent Bit for logs. I use OpenTelemetry for application traces and may use Prometheus exporters and kube-state-metrics for application-specific metrics. I check the add-on version and avoid installing another Fluent Bit or node exporter that duplicates the same telemetry.

### Q3. Is Fluent Bit installed on EC2 too?

> It can be, but it is not mandatory. On a regular EC2 server I usually use CloudWatch Agent for OS and application file logs. Fluent Bit is useful if I need advanced parsing, buffering or routing to multiple destinations. In EKS it commonly runs as a DaemonSet to collect container stdout and stderr.

### Q4. How do you monitor ECS Fargate without a host agent?

> I use native task metrics and Container Insights, `awslogs` or FireLens for logs, and OpenTelemetry instrumentation for APM. Since Fargate abstracts the host, I do not try to install a host-level monitoring agent.

### Q5. How would you monitor an EKS API that is suddenly slow?

> I start with error rate and p95 latency, then trace a slow request through the service and dependencies. I correlate trace IDs with logs, check pod resource pressure, restarts and HPA behavior, and inspect RDS or downstream API latency. I also check recent deployments. I stabilize the service safely and confirm that latency and error rate return to baseline.

### Q6. What happens if CloudWatch retention is not set?

> Logs generally remain indefinitely, which can create cost and compliance issues. I set explicit retention policies and enforce them through infrastructure as code or account-level controls.

### Q7. We need only seven days in CloudWatch and logs from days 7-15 in S3. How do you design it?

> I configure CloudWatch retention for seven days and create a continuous subscription to Firehose and S3 from the moment events are ingested. I set S3 expiration to fifteen days for that application-log prefix. For a recent incident I use Logs Insights; for a ten-day-old incident I locate the archived objects in S3 and query them with Athena or download them. I monitor delivery failures because the archive must be complete before CloudWatch expires the live copy.

### Q8. Why not export CloudWatch logs only after seven days?

> That introduces scheduling, race-condition and retention risks. CloudWatch Logs subscription delivery is the better continuous archival mechanism. S3 already has a copy, but our standard retrieval procedure uses CloudWatch for the first seven days and S3 for the next eight days.

### Q9. How do you retrieve logs from ten days ago?

> I identify the account, Region, application, approximate event time and request or trace ID. Since CloudWatch retains only seven days, I search the S3 archive prefix or use Athena over a normalized archive table. I confirm the event-time filter and log format, extract the relevant records and correlate them with deployment and infrastructure changes.

### Q10. What if Firehose stopped delivering yesterday?

> I treat it as a telemetry data-loss risk. I check Firehose delivery metrics, destination permissions, KMS policies, buffering, S3 errors and CloudWatch subscription throttling. I fix the delivery path, validate with test events and assess the gap. If source logs are still inside the seven-day CloudWatch window, I can plan a one-time export/backfill for the missing interval. I do not assume automatic replay after a prolonged failure.

### Q11. How do you monitor all AWS accounts centrally?

> I create a monitoring account and link source accounts through CloudWatch cross-account observability. I build service dashboards and standard alarm templates, while teams retain ownership of their workloads. I separately stream required log copies to the Log Archive account and aggregate security findings in the Security account.

### Q12. How do you store audit logs for seven years?

> I do not use the short fifteen-day application-log policy. I centralize audit logs in a dedicated protected S3 bucket, use encryption, restricted access, versioning or Object Lock where required, lifecycle transitions appropriate to retrieval needs, and a seven-year retention policy approved by security and compliance. I periodically test retrieval.

### Q13. How do you monitor application availability without user traffic?

> I configure CloudWatch Synthetics canaries to test the API and critical workflows from appropriate Regions or VPCs. I alarm on failed checks and latency, route incidents to the on-call team, and correlate failures with ALB, application and dependency telemetry.

### Q14. How do you distinguish CloudTrail, Config and CloudWatch?

> CloudWatch shows operational metrics, logs, alarms and application performance. CloudTrail records AWS API activity and helps identify who made a change. AWS Config records supported resource configurations and evaluates compliance. I use them together during incident and security investigations.

---

## 11. Quick revision map

```text
EC2 metrics + OS logs       -> CloudWatch Agent
EC2 fleet management        -> SSM Agent
EKS node/pod metrics        -> CloudWatch Agent / Container Insights
EKS container logs          -> Fluent Bit
Application tracing         -> OpenTelemetry + X-Ray / CloudWatch
ECS Fargate logs            -> awslogs / FireLens
Prometheus app metrics      -> Exporters + AMP
Dashboards                  -> CloudWatch / Managed Grafana
Synthetic availability      -> CloudWatch Synthetics
Real-user monitoring        -> CloudWatch RUM
Alerts                      -> CloudWatch Alarms + SNS / EventBridge
API audit                   -> CloudTrail
Compliance                  -> AWS Config
Threats                     -> GuardDuty / Security Hub
Network visibility          -> VPC Flow Logs / Firewall Logs
0-7 days log search         -> CloudWatch Logs Insights
7-15 days log retrieval     -> S3 + Athena / CLI
15-day sample expiration    -> S3 lifecycle
```

---

## 12. Official AWS documentation

- [CloudWatch Agent installation and telemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [CloudWatch Observability EKS add-on and Fluent Bit](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Observability-EKS-addon.html)
- [CloudWatch Logs subscription filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html)
- [CloudWatch Logs real-time subscriptions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html)
- [CloudWatch Logs to Firehose](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-cloudwatch-logs.html)
- [Cross-account subscriptions to Firehose](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CrossAccountSubscriptions-Firehose.html)
- [CloudWatch Logs retention API](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html)
- [CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [CloudWatch RUM](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-RUM.md)

---

## Main writing changes

- Consolidated overlapping monitoring definitions and repeated interview questions.
- Added an interview-ready 60-second answer and practical multi-account architecture.
- Distinguished **CloudWatch Agent, SSM Agent, Fluent Bit, OpenTelemetry Collector, Prometheus exporters and Fargate-native telemetry**.
- Added real EKS/EC2 commands to verify installed agents.
- Included a concrete **7-day CloudWatch + 15-day S3** retention design, CLI examples, S3 lifecycle JSON, and retrieval via Logs Insights, S3 and Athena.
- Explained why continuous streaming is safer than exporting only at day seven, and called out retention, late-arrival, versioning and archive-delivery caveats.
- Kept answers concise enough to speak aloud while preserving operational troubleshooting depth.
