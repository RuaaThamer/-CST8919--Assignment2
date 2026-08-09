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

## Cloud IAM Services Comparison

Source: [Comparing AWS, Azure, and Google Cloud IAM services](https://www.pluralsight.com/resources/blog/cloud/comparing-aws-azure-and-google-cloud-iam-services) — Pluralsight

| Feature | AWS IAM | Microsoft Azure (Entra ID / AD) | Google Cloud (GCP) IAM |
|---|---|---|---|
| *Overview* | Account-bound centralized access service; generally available since May 2011, free with normal account usage. | Azure is an exception — "IAM" generally describes the features of Azure Active Directory; generally available since Feb 2010, free with subscription to certain services, otherwise tiered pricing. | Generally available since May 2016, offered as a free service. |
| *Core Features* | IAM roles are the primary identity mechanism; "trust policies" control which principals can assume roles. Unlike GCP and Azure, AWS makes no distinction between service accounts and regular IAM users. | Roles are decoupled from resources, closer to GCP's model than AWS's; offers both predefined and custom roles, assumed separately by users and service principals. Policies are "role definitions" applied at four hierarchical levels: Management Group, Subscription, Resource Group, and Resource. | Prior to IAM, GCP had only basic roles (Owner, Editor, Viewer); now offers predefined and custom roles. Does not allow true custom policy — only pre-defined policies bound to identities via policy bindings. |
| *Organizational Domain* | Account is AWS's fundamental organizational domain — quotas, limits, and access boundaries apply within a single account. | Organization (via Active Directory) is Azure's fundamental unit. | Project is GCP's most common organizational model, though organizations can also act as a logical boundary. |
| *Limits & Quotas* | Up to 5,000 roles/account (extendable); 10 attached policies per user/role/group (extendable to 20). | 30 roles per organization (not extendable); up to 2,000 role assignments per subscription. | 300 roles per organization and per project (not extendable). |
| *Pricing Model* | Free with normal account usage — foundational. | Free with a subscription to certain services; tiered pricing model otherwise. | Free. |

## Monitoring & Log Analytics Services Comparison

Source: [Monitoring Service Comparison — AWS vs Azure vs GCP (Part 1)](https://medium.com/@richard_64931/monitoring-service-comparison-aws-vs-azure-vs-gcp-part-1-b969b2dd2dfc) — Medium, Richard (cloudstudio.com.au)


| Feature | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
|---|---|---|---|
| *Overview* | Uses distinct services: CloudWatch, CloudTrail, VPC Flow Logs, and X-Ray — not a single all-in-one tool. | Uses Azure Monitor as an all-in-one monitoring service for metrics, logs, and traces. | Uses Cloud Operations Suite (formerly Stackdriver), containing Cloud Monitoring, Cloud Logging, Cloud Trace, Cloud Profiler, and Cloud Debugger. |
| *Log Collection* | CloudTrail collects event logs of actions taken by users, roles, and services (console, CLI, SDK, API); VPC Flow Logs capture network traffic within VPCs; both publish to CloudWatch, the central log repository. | Logs are not collected automatically — users must create a Log Analytics workspace and configure sources to send logs to it. | Logs are grouped into categories: Platform Logs, User-written Logs, Component Logs, Security Logs, and Multi-cloud/Hybrid-cloud Logs, received and indexed by Cloud Logging. |
| *Metric Collection* | CloudWatch collects metrics from AWS services (only when those services are in use — not every service publishes metrics); a CloudWatch agent can be installed on servers for additional metric/log data. | Azure Monitor automatically collects and stores metrics in a metrics database. | Metrics are grouped into Google Cloud Metrics, Agent Metrics, and External Metrics — covering over 1,500 metric types across 100+ GCP services/resources. |
| *Trace Collection* | X-Ray traces user requests as they travel through the entire application; now integrated with CloudWatch for a unified view of logs, metrics, and traces. | Traces are handled via Transaction Diagnostics and Application Map, both features under Application Insights; requires installing the Application Insights Agent or SDK. | Cloud Trace enables distributed tracing, comparable to AWS X-Ray and Azure Application Insights. |



## Policy Inheritance and IAM Management Comparison

Source: [Inherited Policies in AWS, Azure and GCP](https://medium.com/@securitybydevelopers/inherited-policies-in-aws-azure-and-gcp-ca60df7b353a) — Medium, Chorzevski


| Feature | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
|---|---|---|---|
| *Overview* | Utilizes AWS Organizations and Organizational Units (OUs), with management policies attached to OUs and used as guardrails. | Employs scopes for role assignment: Management groups (which can be nested), Subscription, Resource group, and Resource. | Uses a resource hierarchy of levels: Organization, Folders (which can be nested), Project, and Resource. Resources inherit the allow policies of their parent resource. |
| *Core Features* | Management policies currently support only AI services opt-out, backup policies, and tag policies. Supports attaching policies to both specific users and user-groups. | Roles are decoupled from resources — only become effective once assigned to a resource or group of resources. Supports role assignment across all four scope levels, and supports nested user groups. | Roles are decoupled from resources, bound at various hierarchy levels. The effective allow policy for a resource is the union of the policy set at that resource and the policy inherited from its parent. Supports nested groups. |
| *Granting Access to Groups of Users* | Supports attaching roles/policies to both a specific user and a user-group, making it harder to trace a user's effective access. | Supports nested groups, adding further complexity to tracing effective access. | Supports nested groups, adding further complexity to tracing effective access. |
| *Security Risk — Prevention* | AWS's nested OU structure is considered lower-risk since management policies are currently limited to a small set of policy types (AI opt-out, backup, tag). | The ability to assign roles across multiple scopes may lead to granting unintended access to a principal. | The ability to bind roles across multiple hierarchy levels may lead to granting unintended access to a principal. |
| *Security Risk — Detection* | — (not specifically distinguished from Azure/GCP in the article) | Unclear visibility into who has access to what can prevent teams from identifying access that should be removed. | Unclear visibility into who has access to what can prevent teams from identifying access that should be removed. |


## Microsoft Defender for Cloud (Multicloud Security) — Comparison & Overview

Source: [Defending Every Cloud: How Microsoft Defender for Cloud Unifies Security Across Azure, AWS and Google Cloud](https://www.m365.fm/blog/defending-every-cloud-how-microsoft-defender-for-cloud-unifies-security-across-azure-aws-and-google-cloud/) — M365 FM Podcast, Mirko Peters

| Feature | Microsoft Defender for Cloud (Azure, AWS, & GCP Context) |
|---|---|
| *Overview* | Combines CSPM (Cloud Security Posture Management) and CWPP (Cloud Workload Protection Platform) into one solution, letting you manage security posture and protect workloads from a single dashboard across Azure, AWS, and Google Cloud. |
| *Core Features* | • Defender CSPM / Foundational CSPM: agentless vulnerability scanning and data-aware security posture management.<br>• Defender for Servers: threat detection and advanced defenses for Windows and Linux machines.<br>• Defender for Containers: environment hardening and vulnerability assessment for Kubernetes clusters.<br>• Secure Score: a single number reflecting current security level, based on settings, policies, and actions (e.g. MFA use, encryption), used to track progress and prioritize fixes.<br>• Centralized platform for security posture management, threat detection, and compliance automation. |
| *MITRE ATT&CK Mapping* | Maps security alerts to the MITRE ATT&CK framework (a catalog of real-world attacker tactics, techniques, and procedures), helping teams see which attack steps are occurring, understand attack paths, respond faster, and find gaps in their defenses. |
| *Security & Compliance* | Continuously checks compliance against regulatory requirements such as NIST, ISO, and CIS. A Regulatory Compliance dashboard shows current status and gives remediation recommendations. CSPM capability identifies and helps fix weak settings, risky permissions, and misconfigurations (e.g., publicly exposed storage buckets, forgotten test environments). |
| *Pricing Model* | A free tier is available, offering basic security posture management and Secure Score visibility. Enabled directly from the Azure portal on your subscriptions. |
| *Integration & Automation* | • Integrates with Azure Logic Apps for workflow automation (notifications, ticketing, remediation steps).<br>• Integrates with ServiceNow for incident/problem/change management, with bi-directional synchronization keeping both systems aligned.<br>• Connects with SIEM/SOAR platforms, providing bi-directional sync, reduced incident queue size (via alert grouping/enrichment), and a central incident queue for enhanced visibility. |

## Microsoft Sentinel (SIEM/SOAR) — Multicloud Analysis

Source: [Microsoft Sentinel: Full SIEM & SOAR in the Cloud Explained](https://intercept.cloud/en-gb/blogs/microsoft-sentinel) — Intercept, Niels Kroeze

| Feature | Microsoft Sentinel (Cross-Cloud: Azure, AWS, & GCP Context) |
|---|---|
| *Overview* | A cloud-native SIEM (Security Information and Event Management) and SOAR (Security Orchestration, Automation, and Response) solution developed by Microsoft, providing a bird's-eye view of an organization's security posture. Connects with AWS and Google Cloud Platform to provide a single pane of glass for managing multi-cloud security operations. Requires no server installation — fully managed within Azure. |
| *Core Features* | • Data Connectors: ingests data from Azure Activity Logs, Microsoft Defender services, AWS, and GCP, plus generic sources like Syslog, Common Event Format (CEF), and TAXII threat intelligence feeds.<br>• Analytics Alerts: uses AI and machine learning to detect threats and anomalies in real time; over 200 built-in alert rules, plus custom rules built on Kusto Query Language (KQL).<br>• Threat Hunting: proactive hunting using KQL queries and Azure Notebooks (live notebooks combining code, visualizations, and documentation) to search for hidden threats.<br>• Incidents & Investigation: groups related alerts into incidents; investigation tools visually map related entities (users, IPs, devices) and timelines to understand how an attack unfolded. |
| *Security & Compliance* | Built-in tools for compliance tracking and audit-ready reporting help organizations meet regulatory requirements without needing to consolidate data from multiple systems. End-to-end Role-Based Access Control (RBAC) ensures users only see and access what they're authorized to, for secure, role-specific access across the platform. |
| *Pricing Model* | Consumption-based: charges based on the volume of data stored in the Log Analytics workspace and processed for analysis, billed per GB (Pay-As-You-Go, currently $4.30/GB in East US). Commitment Tiers offer a fixed daily price with savings up to ~52% over Pay-As-You-Go at higher volumes. Data retention: first 90 days free, then $0.10/GB/month; an archive tier stores data for up to 7 years at $0.02/GB/month. A free trial offers up to 10 GB/day of ingestion free for the first 31 days. |
| *Integration & Automation* | Automation playbooks are built on Azure Logic Apps, triggered automatically or on demand, and integrate with over 1,000 connectors to automate response actions (triage, escalation, resolution). Also integrates with other Microsoft security tools: Defender for Cloud, Microsoft Entra ID, Defender for Endpoint, Defender for Identity, Defender for Office 365, and Defender for Cloud Apps. |
