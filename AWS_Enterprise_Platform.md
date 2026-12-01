# AWS Enterprise Platform Interview Notes

## Interview Positioning

I explain these AWS services as one **enterprise governance and account-vending model**, not as isolated features. The objective is to provide secure, repeatable AWS accounts where governance, identity, logging, security controls, networking, monitoring, and baseline configuration are applied consistently and automatically.

---

## 1. 60-Second Enterprise Architecture Answer

> I design AWS environments using a multi-account landing-zone approach. AWS Organizations provides the account and OU hierarchy, while AWS Control Tower establishes and governs the landing zone.
>
> I separate security, networking, shared services, non-production, production, sandbox, and suspended accounts based on governance boundaries. Central capabilities such as audit, log archival, network connectivity, and platform services are isolated from application accounts.
>
> For preventive governance, I use Service Control Policies and Control Tower controls. For detective compliance, I use AWS Config. For API auditing, I use AWS CloudTrail. Security findings can be centralized using services such as Security Hub, GuardDuty, and AWS Organizations delegated administration.
>
> For account provisioning, I avoid manual account creation. I use Control Tower Account Factory, and where Terraform-based automation is required, Account Factory for Terraform, or AFT. Account requests go through source control and approval, after which the account is provisioned and customized with the required enterprise baseline.
>
> This model provides repeatability, centralized governance, workload isolation, auditable changes, and a smaller blast radius while allowing application teams to manage their workloads within defined boundaries.

---

## 2. Core Architecture

```text
                            AWS Organization
                                   |
          +------------------------+------------------------+
          |                        |                        |
      Security OU           Infrastructure OU         Workload OUs
          |                        |                        |
    +-----+------+          +------+-------+          +-----+------+
    |            |          |              |          |            |
 Audit      Log Archive   Network     Shared Services NonProd     Prod
                                |          |             |           |
                         Transit Gateway  AFT Mgmt    Dev/QA/Stage  Prod Apps
                                |
                         Direct Connect / VPN
                                |
                        Corporate / On-Premises
```

### Example OU Structure

```text
AWS Organization
|
+-- Management Account
|
+-- Security OU
|   +-- Audit Account
|   +-- Log Archive Account
|   +-- Security Tooling Account
|
+-- Infrastructure OU
|   +-- Network Account
|   +-- Shared Services Account
|   +-- AFT Management Account
|
+-- Non-Production OU
|   +-- Development Account
|   +-- QA Account
|   +-- Staging Account
|
+-- Production OU
|   +-- Application-Prod-01
|   +-- Application-Prod-02
|
+-- Sandbox OU
|   +-- Developer Sandbox Accounts
|
+-- Suspended OU
    +-- Decommissioned Accounts
```

The exact hierarchy varies by enterprise. I design OUs around **governance and policy boundaries**, not simply around the organizational chart.

---

## 3. Core Services: Interview Explanations

### AWS Organizations

AWS Organizations is the foundation for centrally managing a multi-account AWS environment. It provides the organization hierarchy, Organizational Units, consolidated billing, delegated administration, and policy management.

I use separate accounts for development, QA, staging, production, security, central logging, networking, and shared services. This provides stronger security, billing, quota, operational, and blast-radius isolation than placing everything in one account.

### Organizational Units

An OU is a logical grouping of AWS accounts that share governance requirements. Policies can be attached at the root, OU, or account level and inherited through the hierarchy.

I normally separate Production and Non-Production because they require different controls. Production may need stricter Region restrictions, change controls, backup protection, network rules, and restrictions on destructive operations.

### Service Control Policies

An SCP defines the **maximum permissions available** to accounts in an AWS Organization. It does not grant permissions by itself.

Even when an IAM role has `AdministratorAccess`, an explicit SCP deny still blocks the operation. SCPs are useful for enterprise restrictions such as:

- Denying the use of unapproved AWS Regions
- Preventing disabling of CloudTrail, AWS Config, GuardDuty, or Security Hub
- Restricting changes to central logging resources
- Preventing member accounts from leaving the organization
- Restricting high-risk services or operations

SCPs do not replace IAM policies, resource policies, permission boundaries, or session policies. Effective access is determined by the combined AWS policy evaluation logic.

### AWS Control Tower

AWS Control Tower is an AWS-managed service for establishing and governing a multi-account landing zone on top of AWS Organizations.

I explain the relationship as:

- **AWS Organizations** provides the multi-account structure.
- **AWS Control Tower** establishes and governs the landing zone.
- **Control Tower controls** apply preventive, detective, and proactive governance.
- **Account Factory** provides standardized account provisioning.

A typical Control Tower environment includes an Audit account, a Log Archive account, registered OUs, governed accounts, controls, and a standardized provisioning process.

### Control Tower Controls

Control Tower controls help apply governance consistently across the landing zone. Depending on the control, enforcement may use SCPs, AWS Config rules, AWS CloudFormation hooks, or other AWS capabilities.

I classify controls using the following principle:

- **Preventive:** Blocks an unauthorized action before it succeeds.
- **Detective:** Detects a non-compliant resource or configuration.
- **Proactive:** Checks resources before provisioning through supported infrastructure-as-code workflows.

The operating model is:

```text
Prevent -> Detect -> Alert -> Remediate -> Audit
```

### AWS Config

AWS Config records supported resource configurations, maintains configuration history, and evaluates resources against Config rules.

Typical checks include:

- Whether an S3 bucket allows public access
- Whether encryption is enabled
- Whether a security group exposes sensitive ports
- Whether required tags or configurations are present
- Whether a resource has drifted from the required baseline

### AWS Config vs AWS CloudTrail

| Service | Interview explanation |
|---|---|
| AWS Config | Shows what a supported resource configuration is or was and whether it is compliant with configured rules. |
| AWS CloudTrail | Records AWS API activity and helps identify who performed an action, when it occurred, the API operation, and available request context. |

Example: If SSH port 22 changes from a corporate CIDR to `0.0.0.0/0`, AWS Config can identify the configuration change and compliance state. CloudTrail can help identify the principal and API call that made the change.

### AWS Landing Zone

A landing zone is the complete, governed AWS foundation from which accounts and workloads can be securely deployed. It is broader than a VPC.

A landing zone normally covers:

- AWS Organizations and OU hierarchy
- Identity and access model
- Account provisioning
- Preventive and detective governance
- Central logging and audit
- Security services
- Network topology and hybrid connectivity
- Monitoring and alerting
- Backup and recovery standards
- Tagging, cost allocation, and budgets
- Workload account onboarding

### Account Factory for Terraform

AFT combines AWS Control Tower account provisioning with a Terraform-based, source-controlled workflow.

Instead of manually creating and configuring accounts, teams submit account requests as code. After review and approval, AFT works with Control Tower to provision the account and run approved customizations.

AFT normally uses a dedicated management account. I would not run the account-vending automation from an application workload account.

```text
Application Team
      |
      v
Account Request in Git Repository
      |
      v
Pull Request and Approval
      |
      v
AFT Pipeline
      |
      v
Control Tower Account Factory
      |
      v
AWS Account Provisioned
      |
      +--> Global Customizations
      +--> Account-Specific Customizations
      +--> IAM Roles and Identity Baseline
      +--> Security Services
      +--> Networking Configuration
      +--> Monitoring and Logging
      +--> Mandatory Tags and Budgets
```

---

## 4. Real-Time Scenario Questions and Answers

### Scenario 1: Why not let developers create AWS accounts manually?

**Interviewer:** Why can developers not simply create standalone AWS accounts themselves?

**Answer:**

> In an enterprise environment, manually created standalone accounts can have inconsistent identity, logging, networking, security, and billing configurations. I would use AWS Organizations, Control Tower, and a controlled account-vending workflow.
>
> A project submits an account request with details such as account name, owner, environment, OU, cost center, and network requirements. After approval, the account is placed in the correct OU and receives the corporate baseline automatically.
>
> For example, a production account is placed under the Production OU, where stricter SCPs, Control Tower controls, centralized logging, security monitoring, and network policies apply.

### Scenario 2: The organization needs 50 new AWS accounts

**Interviewer:** We need 50 AWS accounts. Would you create them manually?

**Answer:**

> No. I would automate account vending. If the organization uses Control Tower and Terraform, AFT is a suitable option.
>
> Each account request is stored in source control and reviewed through a pull request. AFT then works with Control Tower Account Factory to provision the account and apply global and account-specific customizations.
>
> The baseline can include IAM roles, IAM Identity Center assignments, security services, CloudTrail and Config integration, networking, tags, budgets, monitoring, and backup policies. This makes provisioning repeatable, scalable, and auditable.

### Scenario 3: A developer opens SSH to the internet

**Interviewer:** Someone changes a security group and opens port 22 to `0.0.0.0/0`. How would you detect and respond?

**Answer:**

> I use a prevent, detect, alert, remediate, and audit model.
>
> Where possible, I prevent unsafe configurations using SCPs, Control Tower controls, permission boundaries, infrastructure-as-code policies, and restricted deployment pipelines. For continuous compliance, AWS Config evaluates the security group against an approved rule.
>
> If the resource becomes non-compliant, the finding can be sent through EventBridge to SNS, an incident platform, or an approved remediation workflow. AWS Systems Manager Automation or a Lambda function can remove the unsafe rule if automatic remediation is authorized.
>
> I then use CloudTrail to identify the principal, API operation, time, and source context. I also verify whether the security group was attached to a reachable resource and assess exposure during the affected time window.

### Scenario 4: An administrator tries to disable security services

**Interviewer:** A developer has administrator access in an application account. How do you stop them from disabling mandatory controls?

**Answer:**

> I do not depend only on account-level IAM. The account is placed in the correct OU, and organization-level preventive controls restrict critical actions.
>
> For example, an SCP can deny disabling CloudTrail, Config, GuardDuty, or Security Hub and deny modification of protected log destinations. Because the restriction is enforced above the member account, an application-account administrator cannot override it with an IAM policy.
>
> I would also protect the central Log Archive and Security accounts, use delegated administrators for security services, and generate alerts for attempted control tampering.

### Scenario 5: SCP versus IAM policy

**Interviewer:** What is the difference between an SCP and an IAM policy?

**Answer:**

> IAM policies grant or deny permissions to identities or resources within the applicable policy model. An SCP normally does not grant permissions. It defines the maximum permissions available to accounts or OUs in the organization.
>
> An action must be allowed by the relevant identity and resource policies and must also remain within the SCP boundary. If an SCP explicitly denies an action, an IAM role with `AdministratorAccess` cannot override that denial.

### Scenario 6: Should Dev and Prod use the same OU?

**Interviewer:** Would you place development and production accounts in the same OU?

**Answer:**

> Not necessarily. I design OUs around governance requirements. Development may need controlled flexibility, while production requires stronger restrictions around Regions, networking, security services, backup, privileged access, and destructive operations.
>
> I normally separate Production and Non-Production OUs and apply different policies. I avoid creating too many OUs unless there is a clear policy or operational boundary, because an unnecessarily deep hierarchy becomes difficult to manage.

### Scenario 7: Existing accounts before Control Tower

**Interviewer:** We already have AWS accounts. Must they be recreated before using Control Tower?

**Answer:**

> No. I first assess the existing AWS Organization, OU structure, account baselines, identity model, CloudTrail, Config, networking, and existing policies.
>
> Control Tower can be introduced into an existing organization, and eligible existing accounts can be enrolled into governed OUs. Before enrollment, I identify conflicts such as existing Config recorders, CloudTrail configurations, StackSet issues, missing execution roles, policy conflicts, or unsupported configurations.
>
> I would onboard accounts in phases, starting with a non-production pilot, validate controls and logging, document exceptions, and then proceed to production accounts through change management.

### Scenario 8: A new production account for a Payments application

**Interviewer:** A team asks for a new production account for Payments. Explain the process.

**Answer:**

> The team submits an account request through the approved repository or service catalog. The request includes the account email, account name, OU, application owner, environment, cost center, data classification, Region, and connectivity requirements.
>
> The pull request is reviewed by the platform, security, network, and finance stakeholders as required. After approval, AFT and Control Tower provision the account.
>
> Global customizations apply the enterprise baseline, and account-specific customizations configure the Payments requirements. These can include IAM roles, security tooling, central DNS, Transit Gateway attachment, VPC endpoints, KMS configuration, backup policies, monitoring, budgets, and mandatory tags.
>
> Finally, the team receives access through IAM Identity Center groups rather than long-lived IAM users, and the platform team validates controls, logging, network connectivity, and operational readiness.

### Scenario 9: An AWS Config rule reports non-compliance

**Interviewer:** AWS Config marks a resource as non-compliant. What do you do?

**Answer:**

> I first validate the finding and determine whether it is a genuine policy violation, an approved exception, or a rule-scope problem. I check the resource, Config timeline, rule parameters, and recent CloudTrail events.
>
> For a valid violation, I assess risk and choose manual or automatic remediation based on the control. High-risk exposure, such as a public security-group rule, may require immediate approved remediation. Lower-risk issues may create a ticket with an SLA.
>
> If the resource is intentionally configured, I do not simply suppress the alert. I use a time-bound, approved exception with an owner, business justification, compensating controls, and review date.

### Scenario 10: Prevent workloads in unauthorized Regions

**Interviewer:** How would you restrict teams to approved AWS Regions?

**Answer:**

> I would apply an SCP or relevant Control Tower Region-deny control to the appropriate OUs. The policy must exclude global services and any required central operations so that services such as IAM, Route 53, CloudFront, and AWS Organizations are not unintentionally disrupted.
>
> I would test the policy in a sandbox or dedicated policy-staging OU before production rollout. I would also confirm existing workloads, service dependencies, disaster-recovery requirements, and Control Tower home Region considerations.

### Scenario 11: Protect the central log archive

**Interviewer:** How would you protect enterprise logs from application teams?

**Answer:**

> I place centralized logs in a dedicated Log Archive account that application teams cannot administer. Organization trails and security services deliver logs to centrally controlled destinations.
>
> I use restrictive S3 bucket policies, encryption with controlled KMS permissions, versioning or object-lock requirements where applicable, lifecycle policies, and SCPs that prevent member-account administrators from disabling or altering mandatory logging.
>
> Access is provided only to authorized security and audit roles. I also monitor failed delivery, policy changes, deletion attempts, and unexpected changes to logging configuration.

### Scenario 12: AFT customization fails after account creation

**Interviewer:** The account was created, but the AFT customization failed. What would you check?

**Answer:**

> I separate account provisioning status from customization status. I first confirm that Control Tower successfully created and enrolled the account, then review the AFT pipeline execution and the failing customization stage.
>
> I check Terraform logs, repository configuration, provider assumptions, cross-account execution roles, IAM permissions, state locking, Region settings, module versions, and service quotas. I also verify whether an SCP is denying an action that the Terraform role otherwise allows.
>
> I fix the code or permissions through source control and rerun the supported pipeline. I avoid making undocumented manual changes because that creates drift between the account and the Terraform configuration.

---

## 5. Design and Troubleshooting Principles

### Prevent Before Detect

Use preventive controls for requirements that must never be violated. Use detective controls where continuous monitoring is appropriate or prevention is not technically possible.

```text
Prevent -> Detect -> Alert -> Remediate -> Audit
```

### Separate Platform Ownership from Workload Ownership

The central platform team owns the landing zone, organization policies, identity integration, account vending, central logging, network foundations, and security baselines. Application teams own their workloads within those approved boundaries.

### Use Exceptions Carefully

Every security exception should have:

- A named owner
- Business justification
- Risk assessment
- Compensating control
- Expiry or review date
- Approval record

### Test Organization Policies Safely

Before attaching a new SCP or Control Tower control broadly:

1. Review affected services and global-service exclusions.
2. Test in a sandbox or policy-staging OU.
3. Validate platform automation and break-glass access.
4. Review CloudTrail for denied calls.
5. Roll out progressively to Non-Production and then Production.
6. Maintain a rollback procedure.

---

## 6. Quick Comparison

| Component | How I explain it in an interview |
|---|---|
| AWS Organizations | Centrally organizes and governs multiple AWS accounts. |
| Organizational Unit | Groups accounts based on common governance requirements. |
| Service Control Policy | Defines the maximum available permissions for accounts and OUs; it does not grant access. |
| AWS Control Tower | Establishes and governs a multi-account landing zone. |
| Control Tower controls | Applies preventive, detective, and proactive governance requirements. |
| AWS Config | Records supported resource configurations and evaluates compliance. |
| AWS CloudTrail | Records AWS API activity for auditing and investigation. |
| Account Factory | Provides standardized account provisioning through Control Tower. |
| AFT | Adds Terraform-based, source-controlled account provisioning and customization. |
| Landing Zone | The complete secure and governed AWS foundation. |

---

## 7. Rapid-Fire Interview Answers

### What is the main benefit of multiple AWS accounts?

Security isolation, billing separation, independent quotas, clearer ownership, policy boundaries, and a smaller blast radius.

### Does an SCP grant permission?

No. An SCP defines the maximum available permissions. IAM policies or other applicable policies must still allow the action.

### Can an account administrator override an SCP deny?

No. An explicit SCP deny cannot be overridden by an IAM administrator in the member account.

### Is Control Tower a replacement for AWS Organizations?

No. Control Tower uses AWS Organizations and establishes a governed landing zone on top of it.

### Is AWS Config the same as CloudTrail?

No. Config focuses on resource configuration and compliance. CloudTrail focuses on API activity and actor attribution.

### Is a landing zone only a network design?

No. It includes account structure, identity, governance, logging, security, networking, monitoring, provisioning, cost controls, and workload onboarding.

### Why use a dedicated AFT management account?

It isolates account-provisioning automation, pipelines, state, and execution roles from application workloads and provides a clearer security and operational boundary.

### When would you use AFT?

When the organization uses Control Tower and needs Terraform-based, source-controlled, repeatable account requests and customizations at enterprise scale.

---

## 8. Easy Memory Map

```text
Organizations = ACCOUNT STRUCTURE
OU            = GOVERNANCE GROUPING
SCP           = MAXIMUM PERMISSION BOUNDARY
Control Tower = LANDING-ZONE GOVERNANCE
Config        = CONFIGURATION + COMPLIANCE
CloudTrail    = API ACTIVITY + AUDIT
AFT           = ACCOUNT AUTOMATION WITH TERRAFORM
Landing Zone  = COMPLETE AWS FOUNDATION
```

---

## 9. Official AWS References

- [Planning an AWS Control Tower deployment](https://docs.aws.amazon.com/controltower/latest/userguide/planning-your-deployment.html)
- [Deploy AWS Control Tower in an existing organization](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-control-tower/deploy.html)
- [AFT getting started](https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html)
- [AFT getting started in Markdown format](https://docs.aws.amazon.com/us_en/controltower/latest/userguide/aft-getting-started.md)

---

## 10. Final Interview Closing Statement

> My focus is not only to create AWS accounts. My focus is to create a governed cloud platform where every account is provisioned consistently, security and logging cannot be bypassed by workload administrators, network and identity standards are applied automatically, and all changes remain reviewable and auditable through source control and AWS audit services.
