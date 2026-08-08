# Cloud Service Azure, AWS, Google Cloud 

| Service Domain | Microsoft Azure | Amazon Web Services (AWS) | Google Cloud Platform (GCP) |
| :--- | :--- | :--- | :--- |
| **Identity & Access Management (IAM & SSO)** | Azure Active Directory <br>*(Microsoft Entra ID)* | AWS Identity and Access Management (IAM) / AWS IAM Identity Center | Google Cloud IAM / Workforce Identity Federation |
| **Monitoring & Logging** | Azure Monitor & Log Analytics | Amazon CloudWatch & AWS CloudTrail | Cloud Monitoring & Cloud Logging |
| **Policy Enforcement & Governance** | Azure Policy | AWS Organizations (Service Control Policies - SCPs) | GCP Organization Policies / Assured Workloads |
| **Cloud Security Posture & Protection** | Defender for Cloud | Amazon GuardDuty & AWS Security Hub | Security Command Center (SCC) |
| **SIEM / SOAR (Security Analytics)** | Azure Sentinel | Amazon Security Lake / Amazon OpenSearch Service / AWS Incident Detection and Response | Google Security Operations *(Chronicle SIEM & SOAR)* |

# Compare the Services

# Cloud IAM Services Comparison

| Feature | AWS IAM | Microsoft Azure (Entra ID) | Google Cloud (GCP) IAM |
| :--- | :--- | :--- | :--- |
| **Overview** | Centralized service for managing access to AWS resources securely within an account. | Enterprise-grade identity service managing identities and access for cloud and on-prem apps. | Manages access and authorization across Google Cloud resources via projects and organizations. |
| **Core Features** | RBAC, Roles, Policies, Identity Federation, and Fine-grained Access Control. | SSO, MFA, Conditional Access, B2B/B2C identity, and Hybrid ID management. | Resource hierarchy, RBAC, Custom Roles, and Context-Aware Access. |
| **Security & Compliance** | Complies with ISO, SOC, PCI-DSS, HIPAA; supports IAM Access Analyzer. | Supports ISO 27001, SOC 1/2/3, HIPAA, GDPR; includes Identity Protection. | Comprehensive compliance (ISO, SOC, FedRAMP); context-based security policies. |
| **Pricing Model** | Foundational and free for most standard account usage. | Tiered pricing (Free/P1/P2) based on user licenses/subscriptions. | Generally free for base IAM usage; advanced security features are paid. |
| **DevSecOps Integration** | Seamless with AWS CodePipeline, GitHub (OIDC), and AWS Secrets Manager. | Tight integration with GitHub Actions, Azure Pipelines via Workload Identity Federation. | Supports Workload Identity Federation with CI/CD tools (GitHub, GitLab, Jenkins). |

## Link
[Click here to view the Pluralsight guide on Comparing AWS, Azure, and Google Cloud IAM Services](https://www.pluralsight.com/resources/blog/cloud/comparing-aws-azure-and-google-cloud-iam-services)

# Monitoring & Log Analytics Services Comparison

| Feature | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
| :--- | :--- | :--- | :--- |
| **Overview** | Uses distinct services like Amazon CloudWatch (metrics/logs), AWS CloudTrail (account activity/API logs), and X-Ray (tracing). | Uses Azure Monitor as an all-in-one monitoring service combining metrics, logs, and application insights into Log Analytics workspaces. | Uses Cloud Operations Suite (formerly Stackdriver) integrating Cloud Monitoring, Cloud Logging, and Cloud Trace. |
| **Core Features** | CloudWatch alarms, metric math, Log Insights for log querying, and X-Ray for distributed request tracing. | Metric auto-collection, Kusto Query Language (KQL) for log analytics via workspaces, and Application Insights for tracing. | Uptime checks, alerting policies, Cloud Logging query language, and integrated application performance monitoring. |
| **Security & Compliance** | Encrypted log data via KMS, immutable log storage options, and adherence to standard enterprise frameworks (ISO, SOC, HIPAA). | Secure log storage with role-based access control, customer-managed keys (CMK), and enterprise compliance certifications. | Encrypted log data by default, access controls via IAM, and strict adherence to global security compliance frameworks. |
| **Pricing Model** | Pay-as-you-go based on data ingestion volume, analysis depth, custom metrics, and API request charges. | Tiered and usage-based pricing determined by data ingestion volume, log retention duration, and query execution. | Usage-based pricing depending on the volume of logs ingested beyond free limits, retention policies, and metrics queried. |
| **Integration for DevSecOps** | Integrates with AWS Lambda, EventBridge, and CI/CD tools to automate incident response, alerts, and operational workflows. | Integrates with Azure DevOps, GitHub, and ITSM tools to trigger automated alerts, diagnostics, and remediation scripts. | Integrates with Pub/Sub, Cloud Functions, and CI/CD pipelines to automate security notifications and operational responses. |

## Link
[Monitoring Service Comparison — AWS vs Azure vs GCP (Part 1)](https://medium.com/@richard_64931/monitoring-service-comparison-aws-vs-azure-vs-gcp-part-1-b969b2dd2dfc)

# Policy Inheritance and IAM Management Comparison

| Feature | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud Platform (GCP) |
| :--- | :--- | :--- | :--- |
| **Overview** | Utilizes AWS Organizations and Organizational Units (OUs) with management policies used as guardrails to control structural behavior. | Employs a hierarchical scoping model where roles are assigned and inherited across nested management groups, subscriptions, resource groups, and resources. | Uses a resource hierarchy (Organization, nested Folders, Projects, and Resources) where child resources inherit allow policies from parent levels. |
| **Core Features** | Organization management policies supporting features like AI services opt-out, backup policies, and tag policies. Supports user and user-group attachments. | Role-based access control (RBAC) decoupled from resources. Supports role assignment across four scope levels and nested user groups. | Resource-decoupled IAM roles bound at various hierarchy levels. Calculates effective policies via union rules and supports nested groups. |
| **Security & Compliance** | Designed to prevent broad security drift using top-down management guardrails across OUs, though scoped currently to specific policy types. | Multi-level scope evaluation helps enforce least privilege, though complex inheritance and nested groups can introduce visibility challenges and unintended access risks. | Hierarchical allow-policy inheritance streamlines compliance governance across large projects, while requiring strict tracking to prevent permission drifts. |
| **Pricing Model** | Core organizational and policy governance structures are built-in features included at no direct extra cost with account management. | Core IAM scoping and policy inheritance mechanisms are foundational capabilities included with Azure subscriptions. | Organizational policies and hierarchical inheritance structures are included as native features of the GCP resource management framework. |
| **Integration for DevSecOps** | Integrates with infrastructure-as-code (IaC) and automation scripts to manage organizational units and guardrails consistently across accounts. | Compatible with automated CI/CD deployment pipelines, allowing security policies and scope assignments to be managed programmatically via templates. | Integrates with deployment tools (such as Terraform) to enforce structural organization policies and IAM bindings uniformly across projects and folders. |

## Link
[Inherited Policies in AWS, Azure and GCP](https://medium.com/@securitybydevelopers/inherited-policies-in-aws-azure-and-gcp-ca60df7b353a)

# Microsoft Defender for Cloud (Multicloud Security) Comparison & Overview

| Feature | Microsoft Defender for Cloud (Azure, AWS, & GCP Context) |
| :--- | :--- |
| **Overview** | A comprehensive Cloud Native Application Protection Platform (CNAPP) that provides unified cloud security posture management (CSPM) and cloud workload protection (CWPP) across multi-cloud environments, including Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP). |
| **Core Features** | • Foundational and advanced CSPM with Secure Score tracking across Azure, AWS, and GCP.<br>• Agentless vulnerability scanning and attack path analysis.<br>• Workload protection plans for servers, containers, databases, and serverless resources spanning heterogeneous clouds.<br>• Centralized dashboard visibility mapping security posture across multiple cloud vendors. |
| **Security & Compliance** | • Evaluates and monitors resource compliance against the Microsoft Cloud Security Benchmark (MCSB).<br>• Tracks regulatory frameworks and industry benchmarks (such as CIS, ISO, and PCI standards) uniformly across Azure, AWS, and GCP environments.<br>• Provides automated security recommendations to mitigate compliance drifts and misconfigurations. |
| **Pricing Model** | • **Foundational CSPM:** Offered for free across Azure, AWS, and GCP, providing continuous assessments and Secure Score.<br>• **Advanced Plans (CWPP/Defender CSPM):** Usage-based pricing billed per protected resource type (e.g., vCores for containers, node counts for servers, or database/storage instances).<br>• Pre-purchase commit units are available to optimize multicloud spending. |
| **Integration for DevSecOps** | • Extends security from "code to cloud" by connecting with multi-pipeline environments like GitHub, Azure DevOps, and GitLab.<br>• Correlates pre-production application code findings, secrets scans, and Infrastructure as Code (IaC) misconfigurations with runtime cloud insights.<br>• Triggers pull request (PR) annotations and integrates directly into developer toolchains for swift remediation. |

## Link
[Defending Every Cloud: How Microsoft Defender for Cloud Unifies Security Across Azure, AWS, and Google Cloud](https://www.m365.fm/blog/defending-every-cloud-how-microsoft-defender-for-cloud-unifies-security-across-azure-aws-and-google-cloud/)

# Microsoft Sentinel (SIEM/SOAR) - Multicloud Analysis

| Feature | Microsoft Sentinel (Cross-Cloud: Azure, AWS, & GCP Context) |
| :--- | :--- |
| **Overview** | Microsoft Sentinel is a cloud-native Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) solution that provides a centralized "single pane of glass" platform to detect, investigate, and respond to threats across heterogeneous environments including Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP). |
| **Core Features** | • **Multicloud Data Connectors:** Ingests logs and telemetry seamlessly from cross-cloud environments, such as AWS CloudTrail logs and Google Cloud Audit Logs, alongside Azure Activity data.<br>• **AI & Threat Detection:** Uses machine learning, built-in analytics rules, and behavior analytics to map threats against the MITRE ATT&CK framework.<br>• **Unified Investigation & Hunting:** Advanced query capabilities (using Kusto Query Language - KQL) to hunt for anomalies and track lateral movement across multi-cloud assets. |
| **Security & Compliance** | • Inherits robust cloud-native compliance standards and tamper-proofing frameworks from Azure underlying data architectures.<br>• Provides built-in tracking tools, audit-ready reporting templates, and compliance frameworks to meet regulatory demands without needing manual multi-system data aggregation.<br>• Ensures strict end-to-end Role-Based Access Control (RBAC) so users only access authorized incident views and security telemetry. |
| **Pricing Model** | • Consumption-based pricing model calculated primarily by the volume of data ingested and analyzed per GB.<br>• Decouples data ingestion costs from long-term storage and analytic workloads to optimize expenses across massive multicloud log volumes.<br>• Offers flexible capacity tiers for predictable billing at enterprise scale. |
| **Integration for DevSecOps** | • Integrates with automated workflow engines (such as Azure Logic Apps) to trigger playbooks that respond instantly to cross-cloud security incidents.<br>• Connects smoothly with developer toolchains, CI/CD pipelines, and IT service management (ITSM) systems to automate remediation, isolate compromised cloud resources, and notify security operations teams. |

## Link
[Microsoft Sentinel: Full SIEM & SOAR in the Cloud Explained - Intercept](https://intercept.cloud/en-gb/blogs/microsoft-sentinel)
