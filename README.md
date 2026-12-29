# Microsoft Sentinel — SOC Analyst Lab

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft-Sentinel-0078D4)
![Azure](https://img.shields.io/badge/Microsoft-Azure-0089D6)
![KQL](https://img.shields.io/badge/Language-KQL-purple)
![Blue Team](https://img.shields.io/badge/Security-Blue%20Team-blue)

## Project Overview

This repository documents my hands-on experience deploying, configuring and operating a cloud-based Security Information and Event Management (SIEM) environment using Microsoft Sentinel and Microsoft Defender XDR.

The project is based on the official Microsoft Sentinel Training Lab and focuses on developing practical skills relevant to Security Operations Center (SOC) analysts.

The environment incorporates simulated enterprise security telemetry from multiple sources, enabling practical experience in threat hunting, security event correlation, detection analysis, threat intelligence integration and SIEM administration.

Throughout the project, I also addressed technical challenges related to cloud infrastructure, resource permissions, data ingestion and platform configuration.

---

## Objectives

- Deploy and configure Microsoft Sentinel in Microsoft Azure.
- Integrate Microsoft Sentinel with Microsoft Defender XDR.
- Ingest and validate heterogeneous security telemetry.
- Perform threat hunting using Kusto Query Language (KQL).
- Investigate suspicious network and identity-related activities.
- Analyze detection logic and evaluate detection thresholds.
- Integrate Threat Intelligence and Watchlists.
- Understand data retention, storage tiers and ingestion costs.
- Troubleshoot cloud infrastructure and security monitoring issues.
- Document technical procedures, findings and supporting evidence.

---

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Microsoft Sentinel | SIEM and security analytics |
| Microsoft Defender XDR | Unified security operations and Advanced Hunting |
| Microsoft Azure | Cloud infrastructure and resource management |
| Azure Log Analytics | Security telemetry storage and analysis |
| Microsoft Entra ID | Identity and access management |
| Kusto Query Language (KQL) | Threat hunting and security event analysis |
| Azure Cloud Shell | Cloud resource administration |
| PowerShell | Automation and data ingestion |
| Azure CLI | Azure resource management |
| Azure REST API | Programmatic resource deployment |
| Azure Workbooks | Security monitoring and data visualization |
| Microsoft Defender Threat Intelligence | Threat Intelligence integration |
| MITRE ATT&CK | Adversary behavior classification |
| GitHub | Technical documentation and version control |

---

## Lab Architecture

The laboratory was deployed within a dedicated Azure Resource Group, using a Microsoft Sentinel-enabled Log Analytics workspace located in France Central.

Microsoft Defender was integrated with the workspace as the primary security operations platform.

```mermaid
flowchart TD
    A[Simulated Enterprise Security Telemetry]
    A --> B[CSV Training Datasets]
    B --> C[PowerShell and Azure Logs Ingestion API]
    C --> D[Data Collection Rules and Endpoints]
    D --> E[Azure Log Analytics Workspace]
    E --> F[Microsoft Sentinel]
    F --> G[Microsoft Defender XDR]
    G --> H[Advanced Hunting and KQL]
    G --> I[Detection Analysis]
    F --> J[Threat Intelligence and Watchlists]
    F --> K[Workbooks and Ingestion Monitoring]
```

### Infrastructure Components

- Dedicated Azure Resource Group.
- Log Analytics Workspace.
- Microsoft Sentinel.
- Microsoft Defender integration.
- Azure Automation Accounts.
- Managed Identities.
- Data Collection Rules (DCRs).
- Data Collection Endpoints (DCEs).
- Azure Logic Apps.
- Role-Based Access Control (RBAC).

---

## Security Telemetry & Data Sources

The laboratory incorporated multiple security data sources to simulate a heterogeneous enterprise environment.

| Data Source | Security Visibility |
|---|---|
| Windows Security Events | Authentication and endpoint activity |
| Palo Alto Networks | Firewall events and network traffic |
| CrowdStrike | Endpoint alerts, detections and vulnerabilities |
| AWS CloudTrail | AWS activity and API operations |
| Google Cloud Audit Logs | Cloud infrastructure activity |
| Okta | Authentication and identity security |
| Microsoft 365 | User and collaboration activity |
| Azure Activity | Azure resource operations |
| MailGuard | Email security threats |
| Microsoft Threat Intelligence | Indicators of Compromise |

### Data Ingestion Results

| Metric | Result |
|---|---:|
| Training CSV datasets identified | 21 |
| Successfully processed datasets | 20 |
| Custom datasets processed | 12 / 12 |
| Built-in datasets processed | 8 / 9 |
| Records submitted to built-in tables | 24,210 |
| Dataset processing success rate | 95.24% |

The ingestion process required custom PowerShell automation, schema validation, permission configuration and troubleshooting of Azure data collection resources.

The `CrowdStrikeCases` dataset was excluded due to ingestion stream validation errors. One record from the custom Azure Activity dataset was also omitted during processing.

---

## Practical Experience

### SIEM Deployment & Administration

- Microsoft Sentinel deployment and configuration.
- Log Analytics workspace management.
- Microsoft Defender integration.
- Azure RBAC and managed identity configuration.
- Data connector management.
- Security telemetry ingestion and validation.

### Threat Hunting & KQL

- Security event filtering and aggregation.
- Multi-event correlation.
- Statistical analysis and behavioral baselines.
- Network reconnaissance investigation.
- Port scanning detection concepts.
- Identity-related security investigations.
- Temporal correlation of security events.

### Detection Engineering

- Analysis of existing analytics rules.
- Evaluation of detection thresholds.
- Investigation of suspicious MFA modifications.
- Correlation of authentication and identity events.
- Analysis of potential false positives.
- MITRE ATT&CK mapping.

### Threat Intelligence & Security Enrichment

- Microsoft Defender Threat Intelligence integration.
- Indicators of Compromise (IOCs).
- Microsoft Sentinel Watchlist deployment.
- Business-critical cloud service classification.
- Contextual enrichment of security detections.

### SIEM Data & Cost Management

- Billable data ingestion analysis.
- Workspace consumption monitoring.
- Azure Workbook deployment.
- Data retention management.
- Analytics and Data Lake tiers.
- Data transformation and split ingestion.
- Security monitoring cost optimization.

---

## Key Investigation Scenarios

| Scenario | Data Source | Analysis Technique |
|---|---|---|
| Network reconnaissance | CommonSecurityLog | Distinct destination port analysis |
| Port scanning | Palo Alto Networks | Statistical baselines and percentiles |
| MFA manipulation | OktaV2_CL | Authentication factor event analysis |
| Suspicious authentication | OktaV2_CL | Geographic and temporal correlation |
| Cloud service criticality | AWS service reference data | Watchlist configuration |
| Threat Intelligence monitoring | ThreatIntelIndicators | Connector and ingestion monitoring |
| SIEM consumption | Usage | Data aggregation and visualization |

---

## Technical Challenges & Troubleshooting

Several technical challenges were encountered throughout the deployment and operation of the laboratory.

These included:

- Azure resource deployment restrictions.
- Regional availability limitations.
- Authentication and authorization issues.
- Insufficient resource permissions.
- Data Collection Rule configuration errors.
- CSV schema incompatibilities.
- Invalid ingestion streams.
- Microsoft Defender resource creation errors.
- Changes to Microsoft Sentinel platform functionality.

Troubleshooting involved PowerShell scripting, Azure CLI commands, HTTP request inspection, REST API interactions, permission analysis and KQL-based validation.

Alternative deployment methods were implemented where necessary to overcome limitations encountered during the guided training.

---

## MITRE ATT&CK Coverage

The following MITRE ATT&CK techniques were relevant to the investigation and detection scenarios explored during the project.

| Technique ID | Technique | Tactic |
|---|---|---|
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery | Discovery |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access / Persistence |
| [T1098](https://attack.mitre.org/techniques/T1098/) | Account Manipulation | Persistence / Privilege Escalation |
| [T1556.006](https://attack.mitre.org/techniques/T1556/006/) | Multi-Factor Authentication | Credential Access / Defense Evasion / Persistence |

These mappings represent the behavioral context of the training scenarios. Individual events require further investigation before malicious activity can be confirmed.

---

## Project Progress

| Phase | Status |
|---|---|
| Azure environment setup | ✅ Completed |
| Log Analytics workspace deployment | ✅ Completed |
| Microsoft Sentinel activation | ✅ Completed |
| Microsoft Defender integration | ✅ Completed |
| Training environment deployment | ✅ Completed |
| Security telemetry ingestion | ✅ Completed with documented limitations |
| Threat Intelligence integration | ✅ Completed |
| KQL investigations | ✅ Completed |
| Detection rule analysis | ✅ Completed |
| Network security analysis | ✅ Completed |
| Identity security analysis | ✅ Completed |
| Watchlist resource deployment | ✅ Completed |
| Workspace usage monitoring | ✅ Completed |
| Data retention and tier analysis | ✅ Completed |
| Split ingestion configuration | ✅ Documented |
| Technical documentation | ✅ Completed |

---

## Documentation

### 01 — Environment Setup

[Azure Environment Setup](./setup/01-environment-setup.md)

This document covers the initial Azure infrastructure deployment, workspace configuration, resource management, authentication troubleshooting and Microsoft Sentinel integration.

### 02 — Practical Training & Security Analysis

[Microsoft Sentinel Practical Training](./02-sentinel-training-progress.md)

This document covers the practical security operations activities performed throughout the laboratory, including:

- Threat Intelligence integration.
- Network reconnaissance analysis.
- Statistical detection thresholds.
- Identity security investigations.
- MFA manipulation detection.
- KQL event correlation.
- Watchlist integration.
- SIEM cost management.
- Data retention and storage tiers.
- Data transformation and split ingestion.
- Supporting technical evidence.

---

## Project Scope & Limitations

The laboratory was adapted to the Microsoft Sentinel and Defender platform changes introduced in September 2026.

Several advanced Data Lake workflows, external tool integrations and Microsoft Fabric-dependent capabilities were excluded from the practical implementation.

The project focused on developing core SOC analyst competencies using the available Microsoft Sentinel and Defender environment.

Detection rules provided by the official training laboratory were used to study detection logic, event correlation and investigation techniques.

Watchlist item ingestion, detection enrichment and split ingestion routing were not independently validated end to end.

---

## Learning Outcomes

Upon completing this project, I gained practical experience in:

- Deploying and administering a cloud-based SIEM.
- Working with security telemetry from multiple technologies.
- Investigating suspicious activity using KQL.
- Understanding how detection rules identify potentially malicious behavior.
- Correlating network and identity security events.
- Managing security data ingestion and retention.
- Troubleshooting Azure infrastructure and API-related issues.
- Evaluating the relationship between detection coverage and operational costs.
- Producing structured technical documentation.

---

## Conclusion

This project provided a practical foundation in Security Operations Center workflows, cloud security monitoring and SIEM administration.

It strengthened my understanding of how security teams collect, process, investigate and prioritize security events across enterprise environments.

The experience also developed my ability to troubleshoot technical issues independently, interpret security telemetry and adapt existing procedures to changing cloud technologies.

The knowledge acquired throughout this laboratory will serve as the foundation for independent threat hunting, detection engineering, digital forensics and incident response investigations.

---

## Disclaimer

This is a personal educational cybersecurity project based on Microsoft's official training environment.

All activities were conducted within an authorized laboratory environment using simulated security telemetry.

The documented findings represent training scenarios and should not be interpreted as evidence of actual security incidents within a production environment.

---

## References

- [Official Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/overview)
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Kusto Query Language Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Azure Monitor Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)
- [Microsoft Sentinel Platform Updates](https://learn.microsoft.com/en-us/azure/sentinel/whats-new)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---

**Project Status:** Completed

**Project Type:** Guided Training | Hands-on Laboratory | Blue Team

**Focus:** SOC Analyst | Threat Hunting | SIEM Administration | Cloud Security
