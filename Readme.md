## CST8919-Assignment 2
### Ruaa Thamer

## Cloud Service Azure, AWS, Google Cloud

| Service Domain | Microsoft Azure | Amazon Web Services (AWS) | Google Cloud Platform (GCP) |
|---|---|---|---|
| *Identity & Access Management (IAM & SSO)* | Azure Active Directory (Microsoft Entra ID) | AWS Identity and Access Management (IAM) / AWS IAM Identity Center | Google Cloud IAM / Workforce Identity Federation |
| *Monitoring & Logging* | Azure Monitor & Log Analytics | Amazon CloudWatch & AWS CloudTrail | Cloud Monitoring & Cloud Logging |
| *Policy Enforcement & Governance* | Azure Policy | AWS Organizations (Service Control Policies - SCPs) | GCP Organization Policies / Assured Workloads |
| *Cloud Security Posture & Protection* | Defender for Cloud | Amazon GuardDuty & AWS Security Hub | Security Command Center (SCC) |
| *SIEM / SOAR (Security Analytics)* | Microsoft Sentinel | Amazon Security Lake / Amazon OpenSearch Service / AWS Incident Detection and Response | Google Security Operations (Chronicle SIEM & SOAR) |

# Cloud Security & DevOps Services Comparison: AWS vs. Azure vs. GCP

---

## 1. Identity & Access Management (IAM)

* **Azure:** Azure Active Directory (Microsoft Entra ID)
* **AWS:** AWS IAM & IAM Identity Center
* **GCP:** Cloud Identity & Cloud IAM

| Dimension | Azure (Entra ID) | AWS (IAM / IAM Identity Center) | GCP (Cloud Identity & IAM) |
| :--- | :--- | :--- | :--- |
| **Overview** | A full enterprise identity provider (not just a permissions system): directory services, SSO, and identity verification at the tenant level, above individual subscriptions. | A resource-centric, explicit-deny-by-default permissions system. JSON policy documents attached to users, groups, or roles grant specific actions on specific resource ARNs. | Role-based access control organized around predefined and custom roles, applied at the project, folder, or organization level within a strict resource hierarchy. |
| **Core Features** | SSO, MFA, Conditional Access, Privileged Identity Management (PIM) for just-in-time privileged access, deep Microsoft 365/Intune integration. | Fine-grained JSON policies down to individual API actions, permission boundaries, service-linked roles; IAM Identity Center adds cross-account SSO. | Predefined & custom roles, IAM Deny policies (org/folder/project guardrails), Workload Identity Federation for keyless workload access. |
| **Security & Compliance** | Backed by Microsoft's compliance program; supports ISO 27001 and related ISO standards, SOC 1/2/3 reporting. | Backed by AWS's compliance program; supports ISO 27001 and related ISO standards, SOC 1/2/3 reporting. | Supported by Google Cloud's compliance program; IAM Deny policies help prevent public exposure of resources as a preventive control. |
| **Pricing Model** | Free tier included with a commercial Azure/Microsoft 365 subscription; Premium P1 (~$6/user/mo) and P2 (~$9/user/mo) add Conditional Access, PIM, and identity governance. | Core IAM is free; IAM Identity Center (SSO) is also free with no per-user charges. | Cloud IAM is free with no per-user charges. |
| **DevSecOps Integration** | Service principals and Managed Identities authenticate Azure Pipelines/DevOps jobs; PIM can gate just-in-time pipeline access. | IAM roles attach directly to CodePipeline/CodeBuild; OIDC federation lets GitHub Actions assume short-lived AWS credentials without stored secrets. | Workload Identity Federation (SPIFFE-based, keyless) is a standout for CI/CD — Cloud Build and external CI systems authenticate without long-lived service account keys. |

---

## 2. Monitoring & Log Analytics

* **Azure:** Azure Monitor & Log Analytics
* **AWS:** Amazon CloudWatch (+ CloudTrail)
* **GCP:** Cloud Operations Suite (formerly Stackdriver)

| Dimension | Azure (Monitor & Log Analytics) | AWS (CloudWatch + CloudTrail) | GCP (Cloud Operations Suite) |
| :--- | :--- | :--- | :--- |
| **Overview** | Full-stack observability platform (metrics, logs, traces) with deep integration into other Azure services via Application Insights and Log Analytics workspaces. | AWS's native metrics/log/alarm service, paired with CloudTrail for audit trails of user and API activity across the account. | Unified logging, tracing, and uptime-monitoring dashboard (Cloud Monitoring, Cloud Logging, Cloud Trace) with a multi-cloud/hybrid design inherited from Stackdriver. |
| **Core Features** | Azure Monitor, Log Analytics (KQL queries), Application Insights, custom dashboards, real-time alerting. | Metrics, custom metrics, alarms, dashboards; CloudTrail for governance/audit logging; integrates with incident-management tools. | Cloud Monitoring (metrics), Cloud Logging, Cloud Trace, Cloud Profiler/Debugger; custom dashboards and real-time alerting. |
| **Security & Compliance** | Audit logs feed Azure's regulatory compliance dashboard; supports major standards such as ISO 27001, SOC 2, HIPAA. | CloudTrail logs support audits against standards like ISO 27001, PCI DSS, and SOC reports maintained under AWS's compliance program. | Audit Logs are natively integrated into GCP's monitoring flow, supporting the same class of major compliance standards (ISO 27001, PCI DSS). |
| **Pricing Model** | Pay-as-you-go; free tier for Standard Metrics; log data ingestion starts around $2.30/GB, higher than the other two. | Free for basic monitoring (up to 1M API requests); custom metrics ~$0.30/metric/month; logs ~$0.50/GB ingested. | Lowest entry cost of the three: free tiers for logging (50GB) and monitoring metrics (150MB), plus sustained-use discounts. |
| **DevSecOps Integration** | Deep native integration with Azure Pipelines/DevOps for build & release telemetry; KQL-based alerting feeds directly into incident response. | Metric Streams export near-real-time to S3/Kinesis or partner tools (Datadog, Splunk); integrates with CodePipeline stages for deployment health checks. | Ops Agent and BindPlane support hybrid pipelines; integrates with Cloud Build and third-party CI/CD for build-time telemetry. |

---

## 3. Governance & Policy

* **Azure:** Azure Policy
* **AWS:** AWS Config
* **GCP:** Organization Policy Service

| Dimension | Azure (Policy) | AWS (Config) | GCP (Organization Policy) |
| :--- | :--- | :--- | :--- |
| **Overview** | Enforces resource policies (mostly preventive) across management groups/subscriptions; Azure Blueprints package governance templates for repeatable environments. | A configuration-monitoring and compliance-assessment service — more historian/auditor than preventive gate: tracks resource state and change history over time. | Preventive guardrails expressed as constraints on the resource hierarchy (organization / folder / project); complemented by IAM Deny policies for explicit denies. |
| **Core Features** | Policy assignments & initiatives, automatic remediation tasks, Azure Blueprints for governance + resource templates. | Resource inventory, configuration change history, custom/pre-built compliance rules, Conformance Packs (bundled rule sets), multi-account/region aggregation. | Hierarchical constraints inherited down org → folder → project; IAM Deny policies for guardrails like blocking public resource exposure. |
| **Security & Compliance** | Feeds Azure's regulatory compliance dashboard, covering standards such as ISO 27001, SOC 2, and HIPAA. | Conformance Packs map directly to frameworks including the CIS AWS Foundations Benchmark, PCI DSS, and GDPR. | Pairs with Security Command Center Premium for continuous compliance against CIS GCP Benchmarks, PCI-DSS, and ISO 27001; Assured Workloads adds FedRAMP/HIPAA/ITAR controls. |
| **Pricing Model** | Free — built into the Azure control plane; cost is incurred only by the resources it evaluates or remediates. | Pay per configuration-item recorded, per rule evaluation, and per Conformance Pack evaluation; additional charges for storing history in S3 and querying via Athena. | Free — part of Resource Manager; cost is incurred only through any paired paid services (e.g., Security Command Center Premium). |
| **DevSecOps Integration** | Policy-as-code assignments can gate Azure DevOps releases; Blueprints standardize environments consumed by pipelines. | Integrates with CloudTrail, AWS Organizations, and Lambda for automated remediation workflows; plugs directly into AWS Control Tower guardrails for multi-account baselines. | Constraints are typically enforced through Terraform or Deployment Manager, and can act as policy-as-code gates inside Cloud Build pipelines. |

---

## 4. Cloud Security Posture & Workload Protection

* **Azure:** Microsoft Defender for Cloud
* **AWS:** AWS Security Hub + Amazon GuardDuty
* **GCP:** Security Command Center (SCC)

| Dimension | Azure (Microsoft Defender for Cloud) | AWS (Security Hub + GuardDuty) | GCP (Security Command Center) |
| :--- | :--- | :--- | :--- |
| **Overview** | A CSPM + CWPP platform that also extends to AWS, GCP, and on-premises workloads via Azure Arc — the strongest hybrid/multi-cloud story of the three. | Security Hub centrally aggregates findings from GuardDuty, Inspector, and other AWS security tools; GuardDuty itself is a machine-learning-powered threat-detection service. | GCP's aggregated security and risk-management platform, surfacing findings from built-in detectors (Security Health Analytics, Event Threat Detection, Container Threat Detection). |
| **Core Features** | Secure Score, CSPM + CWPP, threat protection across Azure/AWS/GCP/on-prem, vulnerability assessment. | Security Hub aggregates and normalizes findings across accounts; GuardDuty analyzes VPC Flow Logs, CloudTrail, and DNS logs for anomalies using threat-intel feeds; Amazon Detective visualizes root cause. | Aggregated findings dashboard; Premium tier adds continuous compliance monitoring and Mandiant threat intelligence for human-curated insight into advanced threats. |
| **Security & Compliance** | Built-in regulatory compliance dashboard supporting ISO 27001, SOC 2, HIPAA, and industry-specific benchmarks. | Security Hub findings can be mapped to the CIS AWS Foundations Benchmark and other frameworks via integration with AWS Config. | SCC Premium supports CIS GCP Benchmarks, PCI-DSS, and ISO 27001 continuous compliance monitoring. |
| **Pricing Model** | Free tier covers posture management and recommendations; paid Defender plans (per protected resource — VM, SQL, Storage, Kubernetes, etc.) add threat protection. | Security Hub charges per control-check (roughly $500–$2,000/month for ~500 resources); GuardDuty and Inspector are billed separately and can add $1,000–$3,000/month. | Standard tier is free; SCC Premium is subscription-based for the added compliance and Mandiant threat-intel features. |
| **DevSecOps Integration** | Defender for Cloud's DevOps security (code-to-cloud) integrates with Azure DevOps and GitHub for pre-deployment scanning. | Security Hub integrates with EventBridge and Lambda for automated remediation workflows triggered by findings. | Integrates with Cloud Build, BigQuery for analysis, and third-party SIEM/SOAR platforms for downstream automated response. |

---

## 5. SIEM / SOAR

* **Azure:** Microsoft Sentinel
* **AWS:** AWS Security Lake (+ GuardDuty / Detective)
* **GCP:** Google Security Operations (Chronicle)

| Dimension | Azure (Microsoft Sentinel) | AWS (Security Lake) | GCP (Google Security Operations / Chronicle) |
| :--- | :--- | :--- | :--- |
| **Overview** | A fully managed, cloud-native SIEM and SOAR platform built on Azure — combines native Microsoft 365/Azure telemetry with third-party data sources. | Not a full SIEM by itself: an open, OCSF-standardized security data lake built on S3 that centralizes logs so customers can bring their own SIEM (Splunk, Detective, etc.) for analysis. | A search-first security analytics platform with extensive native log parsing and Mandiant-informed threat detections; ingests data from AWS, Azure, on-prem, and SaaS despite the GCP branding. |
| **Core Features** | Fusion AI + Microsoft Threat Intelligence for correlation, KQL querying, customizable Workbooks, User & Entity Behavior Analytics (UEBA), 400+ data connectors. | Open Cybersecurity Schema Framework (OCSF) for vendor-neutral log normalization; integrates natively with GuardDuty, Security Hub, and Amazon Detective for investigation. | Search-first architecture for querying years of telemetry quickly, thousands of default parsers, YARA-L rules for threat hunting, cloud-agnostic ingestion. |
| **Security & Compliance** | Inherits Microsoft's cloud compliance program (ISO 27001, SOC 2, HIPAA) for the underlying platform and stored data. | Inherits AWS's compliance program; data resides in customer-controlled S3, which supports the same certifications as the rest of the AWS account. | Backed by Google Cloud's compliance program; Mandiant-sourced detections add depth for advanced/nation-state-level threat coverage. |
| **Pricing Model** | Usage-based and transparent, generally priced per GB of data ingested/retained; can become costly at high ingestion volumes given the breadth of features. | Cost-effective and predictable — priced primarily on S3 storage/data-lake usage rather than per-seat or per-feature SIEM licensing. | Subscription-based; positioned as a security analytics platform rather than a traditional per-GB SIEM, so cost structure differs from ingestion-based competitors. |
| **DevSecOps Integration** | Deep integration with Logic Apps for SOAR-style automated playbooks, and with Azure DevOps/Defender XDR for end-to-end response. | Integrates with GuardDuty, Security Hub, and Lambda for automated remediation; customers typically layer a third-party SIEM on top for full SOAR workflows. | Supports integration with SOAR platforms for automated response actions such as isolating compromised endpoints or blocking malicious IPs. |

---

## References

* [AWS Identity and Access Management (IAM) vs. Microsoft Entra ID Comparison](https://www.g2.com/compare/aws-identity-and-access-management-iam-vs-microsoft-azure-active-directory) — *G2*
* [Microsoft Entra ID vs AWS IAM Identity Center vs Google Cloud Identity](https://arnav.au/2026/06/01/microsoft-entra-id-vs-aws-iam-identity-center-vs-google-cloud-identity/) — *Arnav*
* [AWS vs Azure vs GCP: Cloud IAM Comparison Guide](https://www.trustle.com/post/cloud-providers-iam-comparison) — *Trustle*
* [Comparing AWS, Azure, and Google Cloud IAM services](https://www.pluralsight.com/resources/blog/cloud/comparing-aws-azure-and-google-cloud-iam-services) — *Pluralsight*
* [AWS IAM vs Azure AD vs Google IAM](https://www.cloudexpat.com/compare/aws-iam-vs-azure-ad-vs-google-iam/) — *CloudExpat*
* [Cloud Computing for Engineers: AWS vs Azure vs GCP Compared](https://engineersuniverse.com/studios/software-engineering/cloud-computing-aws-azure-gcp-compared) — *Engineers Universe*
* [Cloud Security Comparison: AWS vs. Azure vs. GCP](https://www.pluralsight.com/resources/blog/cloud/cloud-security-comparison-aws-vs-azure-vs-gcp) — *Pluralsight*
* [AWS vs. Azure vs. GCP for DevOps: A Cloud Services Comparison](https://grace-wynn.medium.com/aws-vs-azure-vs-gcp-for-devops-a-cloud-services-comparison-1946f54540fd) — *Grace Wynn on Medium*
* [AWS vs Azure vs GCP: Cloud Cost Comparison](https://demolobby.com/veritisbeta/blog/aws-vs-azure-vs-gcp-cloud-cost-comparison/) — *Veritis Group*
* [Cloud Governance Framework: 4-Step Design Guide](https://www.cloudquery.io/learning-center/four-steps-to-designing-your-cloud-governance-framework) — *CloudQuery*
* [Part 1: AWS Config — The Unsung Hero of Cloud Compliance and Governance](https://dev.to/amara001/part-1-aws-config-the-unsung-hero-of-cloud-compliance-and-governance-20je) — *DEV Community*
* [Part 2: AWS Config Conformance Packs — Compliance Made Simple](https://dev.to/amara001/part-2-aws-config-conformance-packs-compliance-made-simple-50m5) — *DEV Community*
* [AWS Security Hub vs Azure Defender vs GCP Security Command Center: Comparison](https://reintech.io/blog/aws-security-hub-vs-azure-security-center-vs-gcp-security-command-center) — *Reintech*
* [AWS GuardDuty vs. Defender for Cloud vs. GCP Security Command Center](https://www.techleague.io/blog/security/aws-guardduty-vs-defender-for-cloud-vs-gcp-scc-2026/) — *TechLeague*
* [AWS vs. Azure vs. Google Cloud: Security Comparison](https://www.sysdig.com/learn-cloud-native/threat-detection-in-the-cloud-defender-vs-guardduty-vs-security-command-center) — *Sysdig*
* [Microsoft Sentinel vs AWS Security Lake: Top SIEM Tools](https://www.xavor.com/blog/microsoft-sentinel-vs-aws-security-lake/) — *Xavor*
* [GCP SecOps vs Sentinel vs IBM QRadar: Which SIEM Is Best for Enterprise Security?](https://www.cloud4c.com/blogs/gcp-secops-vs-sentinel-vs-ibm-qradar-which-siem-is-the-best) — *Cloud4C*
* [AWS Security vs Azure Security: Full Comparison](https://www.opslyft.com/blog/aws-security-vs-azure-security) — *Opslyft*
