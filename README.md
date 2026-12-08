# Microsoft Sentinel — SOC Analyst Lab

## Project Overview

This repository documents my hands-on experience deploying and operating a cloud-based Security Information and Event Management (SIEM) environment using Microsoft Sentinel.

The project is based on the official Microsoft Sentinel Training Lab and focuses on developing practical skills relevant to Security Operations Center (SOC) analysts.

The repository will contain technical documentation, Kusto Query Language (KQL) queries, detection rules, incident investigations, and supporting evidence.

## Objectives

- Deploy and configure Microsoft Sentinel in Azure.
- Investigate security events from simulated enterprise environments.
- Perform threat hunting using KQL.
- Analyze security alerts and correlate suspicious activities.
- Develop, validate, and tune detection rules.
- Map observed behaviors to the MITRE ATT&CK framework.
- Document investigations using professional incident reports.

## Technologies

| Technology | Purpose |
|---|---|
| Microsoft Sentinel | SIEM and security analytics |
| Microsoft Defender Portal | Centralized security operations |
| Azure Log Analytics | Log storage and analysis |
| Kusto Query Language (KQL) | Security event querying |
| Microsoft Entra ID | Identity and access management |
| MITRE ATT&CK | Adversary behavior classification |
| GitHub | Documentation and project version control |

## Lab Architecture

The environment currently consists of:

- An Azure Resource Group dedicated to the SOC lab.
- A Log Analytics Workspace located in France Central.
- Microsoft Sentinel enabled on the workspace.
- Microsoft Defender integration, with the workspace configured as Primary.

The official training datasets and detection rules will be deployed in the next phase.

## Project Progress

| Phase | Status |
|---|---|
| Azure environment setup | Completed |
| Log Analytics Workspace deployment | Completed |
| Microsoft Sentinel activation | Completed |
| Microsoft Defender integration | Completed |
| Training Lab deployment | Pending |
| KQL investigations | Pending |
| Detection engineering | Pending |
| Incident reporting | Pending |

## Documentation

### Environment Setup

[Azure Environment Setup](setup/01-environment-setup.md)

This document covers the initial Azure configuration, deployment decisions, authentication troubleshooting, and environment preparation.

### Investigations

Incident investigation reports will be added as the laboratory exercises are completed.

### Detection Rules

KQL detection queries and their validation results will be documented throughout the project.

## Methodology

For each investigation, I aim to document:

1. Investigation objectives and initial hypotheses.
2. Relevant security telemetry and data sources.
3. KQL queries and analysis methodology.
4. Evidence and observed findings.
5. MITRE ATT&CK mappings, where applicable.
6. Detection opportunities and limitations.
7. Conclusions and recommended response actions.

## Disclaimer

This is a personal educational project based on Microsoft's official training environment. The datasets represent simulated security activity and should not be interpreted as evidence from a production SOC.

## References

- [Official Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/overview)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

**Project Status:** In Progress
