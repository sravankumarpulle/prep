### AWS Networking, IAM, VPC Endpoints, Firewall and Load Balancer Interview Guide

## 1. Strong 60-Second Answer

> I design AWS networking using a multi-account, hub-and-spoke model. AWS Transit Gateway connects workload VPCs, shared services, inspection VPCs, and hybrid networks. Direct Connect normally provides primary on-premises connectivity, with redundant Direct Connect or Site-to-Site VPN based on availability requirements.
>
> Inside each production VPC, I deploy across at least two Availability Zones. Internet-facing ALBs and NAT Gateways are placed in public subnets, while EC2, EKS, ECS, and databases remain in private subnets. Private workloads use controlled NAT egress only when required. For supported AWS services, I prefer VPC endpoints so traffic can remain on private AWS networking.
>
> I use Security Groups for stateful workload segmentation, NACLs where subnet-level stateless control is required, and AWS Network Firewall for centralized inspection. I choose ALB for Layer 7 HTTP and HTTPS routing, NLB for Layer 4 TCP, UDP, or TLS workloads, and Gateway Load Balancer for virtual network appliances.
>
> During incidents, I follow the complete request path: DNS, routes, Security Groups, NACLs, IGW or NAT, Transit Gateway, firewall, load balancer, target, application, IAM, and logs. I validate each conclusion with VPC Flow Logs, Transit Gateway Flow Logs, Network Firewall logs, ALB access logs, CloudWatch, CloudTrail, Reachability Analyzer, and application logs.

---

## 2. Enterprise VPC Architecture

```text
                              Internet
                                  |
                         Internet Gateway
                                  |
                 +----------------+----------------+
                 |                                 |
          Public Subnet AZ-A                Public Subnet AZ-B
          ALB + NAT Gateway                 ALB + NAT Gateway
                 |                                 |
          Private App AZ-A                  Private App AZ-B
          EC2 / EKS / ECS                   EC2 / EKS / ECS
                 |                                 |
          Private DB AZ-A                   Private DB AZ-B
             RDS/Aurora                        RDS/Aurora

Workload VPCs <-> Transit Gateway <-> Inspection VPC / Shared Services
                                      |
                              Direct Connect / VPN
                                      |
                                  On-Premises
```

### How I explain the design

- Use at least two Availability Zones for production resilience.
- Place internet-facing ALBs and public NAT Gateways in public subnets.
- Keep application compute and databases in private subnets.
- Use one NAT Gateway per Availability Zone when AZ-level egress resilience is required.
- Route private AWS-service traffic through VPC endpoints where supported.
- Use Transit Gateway for scalable VPC and hybrid connectivity.
- Insert AWS Network Firewall through a controlled inspection architecture when centralized filtering is required.
- Avoid public IP addresses on application and database resources unless there is a justified requirement.

---
## VPC Endpoint Types
The three endpoint types I focus on in interviews are **Gateway**, **Interface**, and **Gateway Load Balancer** endpoints.

| Endpoint type | Used for | How traffic is connected | Main controls | Typical cost model |

| Gateway endpoint |I use a Gateway endpoint for S3 and DynamoDB when workloads in the VPC need direct private access through route tables, Gateway endpoints do not use Security Groups and have no hourly endpoint charge, Endpoint policy, IAM, resource policy

| Interface endpoint |  I use an Interface endpoint for supported services that use AWS PrivateLink and private endpoint ENIs. Interface endpoints use Security Groups and private DNS and have hourly, endpoint policy where supported and data-processing costs.

| Gateway Load Balancer endpoint | Transparent insertion of supported virtual network appliances | Route-table target that sends traffic through a Gateway Load Balancer service | Routes, appliance policy, security architecture | Endpoint and data-processing charges |

### S3 design choice
S3 supports both gateway and interface endpoint patterns. For same-VPC workloads, the gateway endpoint is usually the simpler and lower-cost option. 
An S3 interface endpoint is considered when a PrivateLink ENI-based path is required, such as specific hybrid or centrally managed DNS/connectivity patterns. Validate DNS mode, routing, and cost before selecting it.
## 3. Public and Private Subnets

### Interview question: What makes a subnet public?

> A subnet is not public because of its name. A public subnet has a route to an Internet Gateway, normally `0.0.0.0/0 -> igw-id`. A resource also needs suitable public addressing and security rules to communicate with the internet.
>
> A private subnet has no direct route to an Internet Gateway. For outbound IPv4 internet access, it normally routes through a NAT Gateway. For supported AWS services, a VPC endpoint can remove the need to use the NAT path for that service.

### Example route tables

**Public subnet**

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxx
```

**Private application subnet**

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxx
S3 prefix list    vpce-s3-xxxx
```

---

## 4. NAT Gateway

### Interview answer

> A public NAT Gateway provides outbound IPv4 connectivity for workloads in private subnets without allowing unsolicited inbound internet connections to those workloads.

```text
Private EC2
    |
Private Route Table
    |
0.0.0.0/0 -> NAT Gateway
    |
Internet Gateway
    |
Internet
```

### High-availability pattern

```text
Private Subnet AZ-A -> NAT Gateway AZ-A -> IGW
Private Subnet AZ-B -> NAT Gateway AZ-B -> IGW
```

Cross-AZ NAT routing can add dependency and data-processing cost. For production resilience, I normally align each private subnet's default route with a NAT Gateway in the same AZ.

---

## 5. VPC Endpoints

### Interview question: What is a VPC endpoint?

> A VPC endpoint provides private connectivity from a VPC to a supported AWS service, endpoint service, VPC resource, or service network, depending on endpoint type. It reduces dependence on public internet paths. However, private connectivity does not automatically grant authorization. IAM policies, resource policies, endpoint policies, and organization controls still apply.

```text
Without endpoint:
Private workload -> NAT Gateway -> Public service endpoint

With endpoint:
Private workload -> VPC endpoint -> Supported service
```

## 6. VPC Endpoint Types
## VPC Endpoint Types

The three endpoint types I focus on in interviews are **Gateway**, **Interface**, and **Gateway Load Balancer** endpoints.

| Endpoint type | Used for | How traffic is connected | Main controls | Typical cost model |
|---|---|---|---|---|
| Gateway endpoint | Amazon S3 and DynamoDB | Adds service prefix-list routes to selected route tables | Endpoint policy, IAM, resource policy | No hourly endpoint charge | 
| Interface endpoint | Supported AWS private endpoint services | Creates endpoint ENIs with private IP addresses in selected subnets; powered by AWS PrivateLink | Security Groups, private DNS, endpoint policy where supported, IAM | Hourly per AZ plus data processing |
| Gateway Load Balancer endpoint | Transparent insertion of supported virtual network appliances | Route-table target that sends traffic through a Gateway Load Balancer service | Routes, appliance policy, security architecture | Endpoint and data-processing charges |

---

## 8. Endpoint Policy vs IAM Policy

### Interview answer

> An endpoint policy controls what principals, actions, and resources are permitted through that endpoint. An IAM policy controls what the principal is authorized to do. Network connectivity through the endpoint does not grant service access.

A successful request may require all applicable controls to allow it:

```text
SCP / RCP boundary
        +
IAM identity policy
        +
Permissions boundary
        +
Session policy
        +
VPC endpoint policy
        +
Resource policy
        +
KMS key policy, when applicable
        =
Effective permission
```

An applicable explicit deny overrides an allow.

### Example restrictive S3 gateway endpoint policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-app-config/*"
    }
  ]
}
```

In production, also restrict the principal and apply the corresponding bucket policy and IAM role permissions.

---

### 6.1 Gateway Endpoint

Gateway endpoints are available for:

- Amazon S3
- Amazon DynamoDB

They integrate with route tables and do not create endpoint ENIs or use Security Groups.

```text
Private EC2
    |
Private Route Table
    |
S3 prefix list -> Gateway Endpoint
    |
Amazon S3
```

**Key points:**

- Associate the endpoint with the required route tables.
- Restrict access with an endpoint policy where required.
- Apply IAM and S3 bucket or DynamoDB resource policies as applicable.
- Use `aws:SourceVpce` or `aws:SourceVpc` conditions carefully when the service supports them.
- Gateway endpoints are regional and cannot be extended through standard VPC peering or Transit Gateway routing as though they were centrally shared endpoints. Create them in the VPCs that require them.

### 6.2 Interface Endpoint

An interface endpoint uses AWS PrivateLink. AWS creates an endpoint ENI with a private IP address in each selected subnet, with one selected subnet per Availability Zone.

```text
Private Workload
    |
Private DNS
    |
Interface Endpoint ENI :443
    |
AWS PrivateLink
    |
Supported AWS Service
```

**Common enterprise examples:**

- Systems Manager: `ssm`, `ssmmessages`, and `ec2messages` where required by the regional service design
- Amazon ECR API and Docker endpoints
- CloudWatch Logs
- Secrets Manager
- AWS STS
- KMS
- SNS and SQS
- API Gateway private APIs

**Key controls:**

- Endpoint Security Group usually permits TCP `443` from the application Security Group or approved CIDR.
- Workload Security Group permits the required egress.
- Private DNS should normally be enabled for AWS service endpoints when supported.
- VPC DNS resolution and DNS hostnames must be enabled for private DNS behavior.
- Endpoint policy restricts which principals, actions, and resources can use the endpoint where supported.
- IAM and resource policies must independently authorize the operation.
- Deploy endpoint ENIs across the AZs required by the application availability design.

### 6.3 Gateway Load Balancer Endpoint

A Gateway Load Balancer endpoint, or GWLBe, is used to transparently steer traffic to virtual security appliances behind a Gateway Load Balancer.

```text
Workload Subnet
      |
Route Table
      |
GWLBe
      |
Gateway Load Balancer
      |
Firewall / IDS / IPS Appliances
      |
Destination
```

**Typical use cases:**

- Third-party next-generation firewalls
- Intrusion detection and prevention systems
- Deep packet inspection appliances
- Centralized appliance fleets across multiple VPCs or accounts

**Important troubleshooting point:** Ensure the forward and return traffic use the intended inspection path. Asymmetric routing can break stateful inspection.

---

## 7. Gateway Endpoint vs Interface Endpoint

### Interview answer

> I use a Gateway endpoint for S3 and DynamoDB when workloads in the VPC need direct private access through route tables. I use an Interface endpoint for supported services that use AWS PrivateLink and private endpoint ENIs. Gateway endpoints do not use Security Groups and have no hourly endpoint charge. Interface endpoints use Security Groups and private DNS and have hourly and data-processing costs.

### S3 design choice

S3 supports both gateway and interface endpoint patterns. For same-VPC workloads, the gateway endpoint is usually the simpler and lower-cost option. An S3 interface endpoint is considered when a PrivateLink ENI-based path is required, such as specific hybrid or centrally managed DNS/connectivity patterns. Validate DNS mode, routing, and cost before selecting it.

---

## 8. Endpoint Policy vs IAM Policy

### Interview answer

> An endpoint policy controls what principals, actions, and resources are permitted through that endpoint. An IAM policy controls what the principal is authorized to do. Network connectivity through the endpoint does not grant service access.

A successful request may require all applicable controls to allow it:

```text
SCP / RCP boundary
        +
IAM identity policy
        +
Permissions boundary
        +
Session policy
        +
VPC endpoint policy
        +
Resource policy
        +
KMS key policy, when applicable
        =
Effective permission
```

An applicable explicit deny overrides an allow.

### Example restrictive S3 gateway endpoint policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-app-config/*"
    }
  ]
}
```

In production, also restrict the principal and apply the corresponding bucket policy and IAM role permissions.

---

## 9. Troubleshooting an Interface Endpoint

### Scenario

**Interviewer:** A private EC2 instance cannot reach an AWS service even though an interface endpoint exists. What do you check?

**Answer:**

> I verify DNS, endpoint state, endpoint ENIs, Security Groups, NACLs, endpoint policy, IAM authorization, service Region, and application configuration. I do not assume that creating the endpoint automatically changes every application path.

1. **DNS resolution**
   ```bash
   nslookup <service-hostname>
   dig <service-hostname>
   ```
   Confirm the hostname resolves to the expected private endpoint IP addresses.

2. **Private DNS**
   - Confirm private DNS is enabled when required.
   - Confirm VPC DNS resolution and DNS hostnames are enabled.
   - For hybrid DNS, verify Route 53 Resolver inbound/outbound endpoints and forwarding rules.

3. **Endpoint state**
   - Confirm the endpoint is `Available`.
   - Confirm the correct service name and Region were selected.

4. **Endpoint subnets and AZs**
   - Verify endpoint ENIs exist in the required Availability Zones.
   - Confirm subnet IP capacity is available.

5. **Endpoint Security Group**
   ```text
   Endpoint-SG inbound:
   TCP 443
   Source: Application-SG
   ```

6. **Application Security Group and NACL**
   - Confirm workload egress.
   - Confirm NACL rules permit both request and ephemeral return traffic.

7. **Endpoint policy**
   - Confirm the principal, action, and target resource are permitted.

8. **IAM and resource policies**
   - Confirm the workload role has permissions.
   - Check S3 bucket, KMS key, Secrets Manager, SQS, or other resource policies.

9. **Application behavior**
   - Confirm the application uses the expected regional service hostname.
   - Check proxy environment variables, custom DNS, certificate trust, and SDK Region configuration.

10. **Evidence**
    - VPC Flow Logs
    - CloudTrail service events
    - Route 53 Resolver query logs
    - Application and SDK logs
    - Reachability Analyzer where supported for the path

---

## 10. Troubleshooting Private-Subnet Internet Access

### Scenario

**Interviewer:** A private EC2 instance cannot download OS packages. What do you check?

1. **DNS**
   ```bash
   nslookup example.com
   ```
2. **Private route table**
   ```text
   10.0.0.0/16 -> local
   0.0.0.0/0   -> NAT Gateway
   ```
3. **NAT Gateway**
   - State is `Available`
   - Located in the expected public subnet
   - Public NAT has an Elastic IP
   - Correct NAT is referenced by the private route table
4. **Public NAT subnet route**
   ```text
   0.0.0.0/0 -> Internet Gateway
   ```
5. **Security Group egress**
6. **NACL request and ephemeral return rules**
7. **Transit Gateway and centralized firewall routes**, if egress is centralized
8. **Network Firewall policy and symmetric return path**
9. **VPC Flow Logs, TGW Flow Logs, NAT metrics, and firewall logs**
10. **HTTP/TLS test**
    ```bash
    curl -Iv https://example.com
    ```

---

## 11. IAM Authorization Controls

| Control | Interview explanation |
|---|---|
| Identity-based policy | Attached to a user, group, or role and defines identity permissions. |
| Resource-based policy | Attached to a resource such as S3, KMS, SQS, SNS, or Secrets Manager where supported. |
| Permissions boundary | Sets the maximum permissions an IAM user or role can receive from identity policies. |
| Service Control Policy | Defines the maximum available permissions for accounts and OUs in AWS Organizations; it does not grant access. |
| Resource Control Policy | Centrally limits permissions available to resources in supported AWS Organizations scenarios. |
| Session policy | Restricts permissions for a temporary session. |
| VPC endpoint policy | Restricts operations that may pass through the endpoint. |

### Scenario: AdministratorAccess but AccessDenied

**Interviewer:** A developer has `AdministratorAccess`, but `ec2:RunInstances` returns `AccessDenied`. What do you check?

> AdministratorAccess does not guarantee unrestricted access in an enterprise organization. I inspect the complete authorization chain instead of attaching broader policies.

1. Identity policy
2. Permissions boundary
3. Session policy
4. SCPs inherited from root, parent OU, child OU, and account
5. Resource policy where applicable
6. VPC endpoint policy where the request uses an endpoint
7. KMS key policy or grants when encryption is involved
8. Explicit deny conditions
9. CloudTrail request and authorization context

---

## 12. Security Groups and NACLs

### Security Group answer

> Security Groups are stateful controls associated with ENIs and supported resources. I use Security Group references to allow only required communication between tiers.

```text
Internet -> 443 -> ALB-SG
ALB-SG  -> 8080 -> APP-SG
APP-SG  -> 5432 -> DB-SG
```

Preferred database rule:

```text
DB-SG inbound:
TCP 5432
Source: APP-SG
```

Avoid:

```text
TCP 5432 from 0.0.0.0/0
```

### Security Group vs NACL

- Security Groups are stateful and resource/ENI-oriented.
- NACLs are stateless and operate at subnet boundaries.
- NACLs require explicit return-path rules, including relevant ephemeral ports.
- I use Security Groups as the primary workload control and NACLs for an additional subnet boundary when there is a justified requirement.

---

## 13. AWS Network Firewall

### Interview answer

> Security Groups control allowed resource-level connectivity. AWS Network Firewall provides managed centralized inspection using stateless and stateful rule processing. In an enterprise architecture, I can route workload traffic through an inspection VPC using Transit Gateway and Network Firewall endpoints.

```text
Workload VPCs
      |
Transit Gateway
      |
Inspection VPC
      |
AWS Network Firewall
      |
NAT Gateway / IGW / Destination
```

### Rule categories

**Stateless rules** can match:

- Source and destination IP
- Protocol
- Source and destination port
- TCP flags and other packet attributes

**Stateful rules** can support:

- Connection-aware filtering
- Suricata-compatible rules
- Domain-list filtering
- Threat-signature managed rule groups
- Protocol and application-oriented inspection

### Troubleshooting after firewall insertion

1. Verify workload subnet routes.
2. Verify Transit Gateway associations and propagations.
3. Verify inspection VPC route tables.
4. Verify the firewall endpoint exists in the relevant AZ.
5. Review stateless rules, stateful rules, defaults, and evaluation order.
6. Confirm forward and return paths are symmetric.
7. Check Network Firewall alert and flow logs.
8. Check VPC and Transit Gateway Flow Logs.
9. Test DNS separately from TCP and TLS.

---

## 14. Elastic Load Balancer Types

| Load balancer | Layer | Typical use |
|---|---|---|
| Application Load Balancer | Layer 7 | HTTP/HTTPS, APIs, host-based and path-based routing |
| Network Load Balancer | Layer 4 | TCP, UDP, TLS, static IP requirements, high-throughput and low-latency workloads |
| Gateway Load Balancer | Layer 3/4 integration | Scaling and inserting firewalls, IDS/IPS, and virtual network appliances |

### ALB example

```text
api.company.com/orders/* -> Orders Target Group
api.company.com/payments/* -> Payments Target Group
portal.company.com/* -> Frontend Target Group
```

### Secure HTTPS exposure

```text
Route 53
    |
api.company.com
    |
ALB :443 + ACM certificate
    |
Listener rules
    |
Target Group
    |
Private EC2 / ECS / EKS
```

Implementation steps:

1. Issue or import the certificate in AWS Certificate Manager.
2. Create an ALB across at least two subnets/AZs.
3. Configure an HTTPS listener on `443`.
4. Attach the certificate and approved security policy.
5. Configure host or path rules.
6. Configure target groups and health checks.
7. Allow the application port only from `ALB-SG`.
8. Create a Route 53 alias record.
9. Enable required access logs, CloudWatch alarms, and monitoring.
10. Add AWS WAF for applicable internet-facing web workloads.

---

## 15. Load Balancer Troubleshooting Scenarios

### ALB returns 502

> A 502 normally makes me investigate failed communication or an invalid response between the ALB and the target.

Check:

1. Target health and reason codes
2. Target group port and protocol
3. Application Security Group permits traffic from `ALB-SG`
4. Application process is listening on the correct interface and port
5. HTTP versus HTTPS mismatch between target group and backend
6. Connection resets, malformed responses, or TLS negotiation errors
7. ALB access logs, application logs, and CloudWatch metrics

```bash
curl -v http://localhost:8080/health
ss -lntp
```

### ALB returns 503

> One of my first checks is whether the listener rule has a target group with registered, usable, healthy targets.

Check:

- Listener rule and target group association
- Registered targets
- Health-check path, port, protocol, success codes, timeout, and thresholds
- Application binding and readiness
- Auto Scaling, ECS service, or EKS ingress/controller health

Example issue:

```text
Configured health check: /actuator/health
Actual endpoint:         /health
Result: all targets unhealthy
```

### ALB returns 504

> A 504 makes me investigate whether the backend failed to respond within the expected time. I do not immediately increase the timeout because that can hide application or dependency latency.

Check:

- Application response time
- Database latency and connection pools
- Downstream API latency
- CPU, memory, threads, and file descriptors
- Security path and packet loss
- ALB idle timeout
- Application and dependency logs

---

## 16. Route 53 and Hybrid DNS Scenario

### Scenario

The ALB DNS name works, but `api.company.com` does not.

1. Run:
   ```bash
   nslookup api.company.com
   dig api.company.com
   ```
2. Verify the Route 53 public or private hosted zone.
3. Verify the alias or record points to the correct ALB.
4. Check domain NS delegation.
5. Check split-horizon DNS conflicts.
6. For hybrid DNS, verify:
   ```text
   On-Prem DNS
       |
   Conditional Forwarder
       |
   Route 53 Resolver inbound/outbound endpoint
       |
   Private Hosted Zone
   ```
7. Check Resolver rules, associations, Security Groups, NACLs, and query logs.

---

## 17. Hybrid Connectivity

```text
Corporate Data Center
        |
Redundant Customer Routers
        |
Direct Connect + Backup DX or Site-to-Site VPN
        |
Direct Connect Gateway / Transit Gateway
        |
+-------+----------------+----------------+
|                        |                |
Network VPC          Shared VPC      Workload VPCs
```

### Direct Connect failure answer

> I design redundancy before the failure. Production should not depend on one physical Direct Connect path. Based on business requirements, I use redundant connections in separate locations or devices, and possibly Site-to-Site VPN as backup. BGP attributes and route design determine the preferred and failover paths. I test failover periodically and monitor BGP sessions and tunnel health.

---

## 18. EC2-to-RDS Troubleshooting

```text
EC2 / Application-SG -> TCP 5432 -> PostgreSQL RDS / DB-SG
```

1. Resolve the RDS hostname.
   ```bash
   nslookup mydb.xxxx.rds.amazonaws.com
   ```
2. Test the port.
   ```bash
   nc -vz mydb.xxxx.rds.amazonaws.com 5432
   ```
3. Confirm `DB-SG` permits TCP `5432` from `Application-SG`.
4. Confirm application egress.
5. Verify routes if VPC Peering, Transit Gateway, VPN, or Direct Connect is involved.
6. Verify NACL request and return traffic.
7. Check RDS status, failover, maintenance, and events.
8. If TCP succeeds, move to credentials, Secrets Manager, IAM DB authentication, database permissions, and TLS configuration.

---

## 19. Private EC2 Administration

### Interview answer

> I prefer AWS Systems Manager Session Manager instead of exposing SSH port 22 to the internet. Administrators authenticate through corporate federation and IAM Identity Center, activity is authorized using IAM, and sessions can be logged according to enterprise standards.

```text
Administrator
    |
Corporate Federation / IAM Identity Center
    |
Systems Manager Session Manager
    |
SSM Agent on Private EC2
```

For an instance without NAT or internet access, provide the required Systems Manager interface endpoints, regional service access, DNS, endpoint Security Groups, instance profile, and SSM Agent configuration.

---

## 20. Strong Production Scenario

### Interview question

**Production API is down. DNS resolves, the ALB responds, but users receive 503. Explain exactly what you do.**

> First, I establish the impact, affected Regions or tenants, and whether the issue followed a deployment or infrastructure change. Because DNS resolves and the ALB responds, I move downstream to the listener rule and target group.
>
> I check whether targets are registered and healthy. If they are unhealthy, I inspect the health-check reason, path, port, protocol, success code, and timeout. I verify that the application Security Group permits the application port from the ALB Security Group. I then test the health endpoint from inside the VPC.
>
> If the application does not respond, I check EC2, ECS, or EKS health, CPU, memory, restarts, deployment state, application logs, and dependencies such as RDS, Redis, SQS, or external APIs. If the application responds locally but remains unhealthy, I focus on target-group settings, Security Groups, NACLs, routing, and application binding.
>
> I restore service using the safest reversible action, such as rolling back a deployment, correcting the health check, or restoring healthy capacity. After recovery, I document the timeline and root cause and add preventive validation, alarms, or deployment gates.

---

## 21. Senior Troubleshooting Framework

```text
1. DNS
   |
2. Route Table
   |
3. Security Group
   |
4. Network ACL
   |
5. IGW / NAT / VPC Endpoint
   |
6. TGW / Peering / DX / VPN
   |
7. Firewall / Inspection
   |
8. ALB / NLB / Target Group
   |
9. Target / Application / Dependency
   |
10. IAM / Endpoint / Resource Policy
   |
11. Logs, Metrics, and Change Timeline
```

Evidence sources:

- Amazon CloudWatch metrics and logs
- AWS CloudTrail
- VPC Flow Logs
- Transit Gateway Flow Logs
- AWS Network Firewall logs
- ALB access logs
- Route 53 Resolver query logs
- AWS Config
- VPC Reachability Analyzer
- NAT Gateway metrics
- EC2, ECS, EKS, RDS, and application logs

---

## 22. Rapid-Fire Answers

### ALB vs NLB

ALB is Layer 7 and supports HTTP/HTTPS routing. NLB is Layer 4 and is suitable for TCP, UDP, TLS, static IP, high-throughput, and low-latency requirements.

### NAT Gateway vs Internet Gateway

An Internet Gateway provides a VPC path to and from the internet for appropriately addressed and routed resources. A public NAT Gateway provides translated outbound IPv4 internet connectivity for private-subnet workloads.

### Security Group vs NACL

Security Groups are stateful and associated with ENIs or supported resources. NACLs are stateless and operate at subnet boundaries, so return-path and ephemeral-port rules matter.

### VPC endpoint vs NAT Gateway

A VPC endpoint provides private connectivity to a supported destination. NAT Gateway provides general translated outbound IPv4 connectivity. Neither grants application authorization.

### Gateway vs Interface endpoint

Gateway endpoints are route-table based and support S3 and DynamoDB. Interface endpoints use PrivateLink ENIs, Security Groups, and private DNS for supported services.

### Gateway Load Balancer endpoint

A GWLBe is a route-table target used to steer traffic transparently through virtual security appliances behind a Gateway Load Balancer.

### Route 53

Route 53 provides public and private DNS, routing policies, health-check integrations, and Resolver endpoints/rules for hybrid DNS.

### Transit Gateway

Transit Gateway is a regional network transit hub that simplifies connectivity between many VPCs and hybrid networks compared with a large peering mesh.

### Direct Connect

Direct Connect provides dedicated connectivity between customer networks and AWS. Enterprise production designs normally include redundant connections and tested failover.

### AWS Network Firewall

AWS Network Firewall is a managed network inspection service that supports stateless and stateful rule processing.

### AWS PrivateLink

AWS PrivateLink provides private service connectivity through interface endpoints and private IP addresses without requiring the normal public-internet path.

---

## 23. Overall Enterprise AWS Architecture Answer

> I start with an AWS Organizations multi-account landing zone governed by Control Tower. I separate Security, Network, Shared Services, Non-Production, and Production accounts based on governance boundaries.
>
> For networking, I use a hub-and-spoke model with Transit Gateway connecting workload VPCs, centralized services, inspection, and hybrid networks. Direct Connect provides primary enterprise connectivity to on-premises, with redundant Direct Connect or VPN connectivity based on the availability requirement.
>
> Inside workload VPCs, I distribute resources across multiple Availability Zones. Internet-facing ALBs can reside in public subnets, while EC2, ECS, EKS, and databases remain private. Private workloads use controlled NAT egress when they need general outbound IPv4 connectivity. For private access to supported services, I use the appropriate VPC endpoint type: Gateway endpoints for S3 and DynamoDB, Interface endpoints for PrivateLink-supported services, and Gateway Load Balancer endpoints for transparent appliance insertion.
>
> I use Security Groups for workload-level segmentation, IAM and organization policies for authorization boundaries, and Network Firewall where centralized inspection is required. Route 53 provides DNS, and I select ALB, NLB, or GWLB according to Layer 7, Layer 4, or appliance-insertion requirements.
>
> For troubleshooting, I follow the traffic path rather than randomly changing configuration. I verify DNS, routes, Security Groups, NACLs, NAT or VPC endpoints, Transit Gateway, firewall policy, load-balancer health, backend applications, and IAM or resource policies. I validate conclusions using CloudWatch, CloudTrail, Flow Logs, firewall logs, load-balancer access logs, Reachability Analyzer, and application logs.

---

## 24. Interview Memory Shortcut

```text
AWS CONNECTIVITY

DNS
 |
ROUTE
 |
SG / NACL
 |
IGW / NAT / VPC ENDPOINT
 |
TGW / PEERING / DX / VPN
 |
FIREWALL
 |
ALB / NLB / GWLB
 |
TARGET
 |
APPLICATION + DEPENDENCIES
 |
IAM + ENDPOINT + RESOURCE POLICY
 |
LOGS + METRICS + CHANGE TIMELINE
```

### VPC endpoint shortcut

```text
Gateway endpoint = S3 + DynamoDB + Route Tables
Interface endpoint = PrivateLink + ENIs + Security Groups + Private DNS
GWLB endpoint = Transparent routing to security appliances
```

---

## 25. Official AWS References

- [Example VPC with private subnets and NAT](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [IAM and STS interface VPC endpoints](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_interface_vpc_endpoints.html)
- [Configure an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html)
- [Access AWS Network Firewall using an interface endpoint](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-interface-endpoints.html)
- [AWS Prescriptive Guidance for VPC endpoints](https://docs.aws.amazon.com/prescriptive-guidance/latest/robust-network-design-control-tower/vpc-endpoints.html)

---

## Main Writing Changes

- Removed repeated service definitions and duplicated troubleshooting questions.
- Added one concise 60-second enterprise architecture answer.
- Grouped the material by traffic flow: VPC, endpoints, IAM, firewall, load balancing, hybrid connectivity, and troubleshooting.
- Expanded VPC endpoints into Gateway, Interface, and Gateway Load Balancer endpoint types.
- Added endpoint selection guidance, access-control layers, cost considerations, DNS behavior, and troubleshooting checks.
- Rewrote answers in a natural format that can be spoken directly in senior DevOps, SRE, platform-engineering, and cloud-infrastructure interviews.
