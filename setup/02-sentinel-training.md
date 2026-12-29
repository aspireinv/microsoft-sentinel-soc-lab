# Microsoft Sentinel & Defender XDR – Practical Training Progress

## Overview

Following the initial environment deployment and telemetry ingestion, I began working through the official Microsoft Sentinel training lab to develop practical experience with Microsoft Sentinel and Microsoft Defender XDR.

This ongoing phase focuses on understanding security telemetry, KQL-based investigations, detection logic, and the capabilities available within the Microsoft unified security operations platform.

Rather than documenting every guided exercise individually, this entry summarizes the practical activities completed so far.

---

## 1. Microsoft Threat Intelligence Integration

I installed and successfully connected the Microsoft Threat Intelligence data connector to Microsoft Sentinel.

The connector enables the integration of Indicators of Compromise (IOCs) from Microsoft Defender Threat Intelligence (MDTI).

![Microsoft Threat Intelligence connector configuration](../images/mdti-connector.webp)

The connector is associated with the following tables:

- `ThreatIntelIndicators`
- `ThreatIntelObjects`

![Successful MDTI connection](../images/mdti-connection-success.webp)

The connection was successfully established. Threat Intelligence data ingestion had not yet been verified at the time of this documentation.

This exercise provided practical experience with:

- Microsoft Sentinel data connectors.
- Threat Intelligence integration.
- Indicators of Compromise (IOCs).
- Understanding how threat intelligence can support security investigations and detection rules.

---

## 2. Advanced Hunting and Network Reconnaissance

Using Microsoft Defender Advanced Hunting, I analyzed Palo Alto Networks firewall telemetry stored in the `CommonSecurityLog` table.

The investigation focused on identifying potentially suspicious network reconnaissance patterns by examining blocked and incomplete connections.

The analysis involved:

- Filtering relevant firewall events.
- Grouping connections by source and destination IP addresses.
- Counting distinct destination ports.
- Calculating averages, percentiles, and maximum values.
- Evaluating potential thresholds for port scanning detection.

### Statistical Analysis Results

| Metric | Distinct Destination Ports |
|---|---:|
| Average | 1.49 |
| P50 | 1 |
| P90 | 2 |
| P95 | 2 |
| P99 | 25 |
| Maximum | 25 |

![Network reconnaissance statistical analysis](../images/port-scan-baseline.webp)

The results showed that most source-destination pairs contacted only one or two distinct ports, while the upper end of the distribution reached 25 ports.

This exercise demonstrated how statistical baselines can support anomaly detection and how detection thresholds can be adapted to observed network behavior instead of relying exclusively on arbitrary static values.

### MITRE ATT&CK Reference

- **T1046 – Network Service Discovery**

---

## 3. Identity Security and MFA Investigation

I investigated identity-related security events using the `OktaV2_CL` custom table.

The objective was to identify successful Multi-Factor Authentication (MFA) configuration changes that could be relevant during an account compromise investigation.

The following event types were analyzed:

| Event Type | Description |
|---|---|
| `user.mfa.factor.deactivate` | Deactivation of an existing SMS authentication factor |
| `user.mfa.factor.reset_all` | Reset of all MFA factors |
| `user.mfa.factor.update` | Enrollment of a new TOTP authentication factor |

![Okta MFA event investigation](../images/okta-mfa-events.webp)

The query returned three successful MFA-related events.

This exercise demonstrated how identity provider logs can provide visibility into authentication configuration changes and potentially suspicious account activity.

Such events can be relevant when investigating account takeover, unauthorized authentication changes, or potential persistence mechanisms.

---

## 4. MFA Detection Logic and Event Correlation

Following the investigation of individual MFA events, I examined and executed an existing training detection rule designed to correlate successful authentication events from an unexpected geographic location with MFA configuration changes.

The detection logic uses KQL to:

- Identify successful authentication events.
- Identify successful MFA configuration changes.
- Filter authentication events originating outside the expected geographic location.
- Correlate events using usernames and source IP addresses.
- Apply a 30-minute correlation window.

### Investigation Results

| Indicator | Observed Value |
|---|---|
| Source IP Address | `198.51.100.42` |
| Source Country | Russia (RU) |
| Expected Country | Australia (AU) |
| Correlation Window | 30 minutes |
| Matching Events | 3 |

![MFA event correlation and detection rule](../images/mfa-correlation-rule.webp)

The query returned three matching MFA events associated with the same account and source IP address.

The IP address belongs to a documentation address range and is part of the simulated training dataset.

This exercise demonstrated how combining authentication events with security configuration changes can provide additional context and support the identification of potentially suspicious behavior.

It also provided practical experience with KQL operators such as:

- `let`
- `where`
- `project`
- `join`
- `between`

The detection rule was provided by the official Microsoft Sentinel training lab and analyzed as part of the learning process.

### MITRE ATT&CK References

- **T1098 – Account Manipulation**
- **T1556 – Modify Authentication Process**

---

## 5. Technical Skills Developed

| Area | Practical Experience |
|---|---|
| SIEM | Microsoft Sentinel |
| XDR | Microsoft Defender Advanced Hunting |
| Query Language | Kusto Query Language (KQL) |
| Threat Intelligence | MDTI connector configuration |
| Network Security | Palo Alto Networks firewall log analysis |
| Statistical Analysis | Percentiles and behavioral baselines |
| Identity Security | Okta authentication and MFA events |
| Threat Hunting | Identification of suspicious activity |
| Detection Engineering | Existing detection rule analysis |
| Event Correlation | Identity, IP address, and temporal correlation |
| MITRE ATT&CK | Mapping observed behavior to attack techniques |

---

## 6. Watchlist Integration


### Objective

Enrich security detections with business context using Microsoft Sentinel Watchlists.

### Watchlist Configuration

A custom Watchlist named `BusinessCriticalAWS` was configured to classify AWS services according to their business criticality.

The `EventSource` field was selected as the SearchKey to enable correlation with AWS CloudTrail telemetry.

![Watchlist configuration](../images/creating-watchlist.png)

### Watchlist Deployment

Due to an error in the Microsoft Defender creation wizard, the Watchlist resource was successfully deployed using Azure Cloud Shell, PowerShell and the Azure Resource Manager REST API.

![Watchlist deployment](../images/creating-watchlist-success.png)

### Detection Enrichment

The Watchlist can be accessed through KQL using:

```kql
_GetWatchlist('BusinessCriticalAWS')
```

The objective is to enrich AWS security detections with business criticality information and improve alert prioritization.

Resource deployment was successful. Item ingestion and detection rule enrichment remain pending final verification.

### Security Relevance

- Contextual enrichment of security events.
- Risk-based alert prioritization.
- Business-critical asset identification.
- Cloud security monitoring.

---

## 7. Cost Management & Ingestion Analysis


### Objective

Monitor SIEM data ingestion, identify high-volume data sources and evaluate cost optimization opportunities.

### Data Ingestion Analysis

The `Usage` table was queried through KQL to analyze billable data ingestion over the last 30 days.

![Data ingestion analysis](../images/checking-usage.png)

The analysis identified `ThreatIntelIndicators` as the primary source of billable telemetry within the workspace.

### Workspace Usage Report

The Workspace Usage Report workbook was installed through the Microsoft Sentinel Content Hub to visualize workspace consumption and ingestion trends.

![Workspace Usage Report installation](../images/installing-workbook.png)

### Workspace Monitoring

Weekly and monthly ingestion patterns were analyzed using the deployed workbook, revealing variations in data consumption and a significant ingestion increase on December 27.

![Workspace usage monitoring](../images/checking-usabe-by-workbook.png)

One workbook visualization required additional resource configuration.

### Security Relevance

- SIEM ingestion and consumption monitoring.
- Identification of high-volume data sources.
- Detection of abnormal ingestion patterns.
- Operational cost optimization.
- Balancing security visibility and resource consumption.

---

## 8. Table Management, Tiers & Retention

Microsoft Sentinel table management was explored to understand how security telemetry is stored, retained and processed across different storage tiers.

The main areas covered included:

- Analytics and Data Lake tiers.
- Data retention policies.
- Storage and ingestion costs.
- Real-time detection requirements.
- Historical security investigations.

This provided practical knowledge of how SOC teams can balance detection coverage, data availability and operational costs.

---

## 9. Platform Updates and Adaptation

Following the Microsoft Sentinel and Defender platform updates introduced in September 2026, several procedures described in the original training material changed for newly onboarded environments.

Microsoft introduced an integrated Sentinel SIEM and Data Lake onboarding experience, eliminating the need for separate Data Lake onboarding in new deployments.

Additional changes included:

- Integrated Data Lake management through Table Management.
- Interactive KQL queries through Advanced Hunting.
- Advanced data processing and custom security analytics through Microsoft Fabric.
- Updated Microsoft Sentinel MCP capabilities and tool collections.

Consequently, several legacy Data Lake workflows, advanced analytics and external tool integrations were excluded from the practical implementation of this project.

The lab was adapted to the updated platform architecture, focusing on the security monitoring and administration capabilities available within the deployed environment.

[Microsoft Sentinel Platform Updates — September 2026](https://learn.microsoft.com/en-us/azure/sentinel/whats-new#september-2026)

---

## 10. Data Transformation & Split Ingestion

### Objective

Optimize security telemetry ingestion by selectively routing events between the Analytics and Data Lake tiers according to their detection value.

### Split Rule Configuration

A split ingestion rule was configured for the `CommonSecurityLog` table using the following KQL condition:

```kql
Activity in ("drop", "deny", "reset-both")
```

![CommonSecurityLog split ingestion rule](../images/creating-split-rule.png)

The rule was designed to retain denied, dropped and reset connections in the Analytics tier while routing the remaining events to the Data Lake tier.

This approach prioritizes firewall events relevant to network reconnaissance detection while preserving historical telemetry for further investigations.

### Security Relevance

- Selective security telemetry ingestion.
- SIEM cost optimization.
- Data lifecycle management.
- Prioritization of detection-relevant events.
- Historical data preservation.

Split ingestion requires careful consideration of existing detection rules, as excluding specific events from the Analytics tier may introduce gaps in real-time detection coverage.

---

## 11. Project Completion

**Project Status: Completed**

This project concludes the guided Microsoft Sentinel training phase of my cybersecurity portfolio.

Throughout the lab, I gained practical experience deploying, configuring and operating a cloud-based SIEM environment using simulated enterprise security telemetry.

### Technical Skills Developed

- Microsoft Sentinel administration.
- Microsoft Defender XDR and Advanced Hunting.
- Kusto Query Language (KQL).
- Security telemetry ingestion and validation.
- Data Collection Rules (DCRs) and Data Collection Endpoints (DCEs).
- Threat Intelligence integration.
- Network reconnaissance detection.
- Statistical analysis and detection threshold tuning.
- Identity security and MFA event investigation.
- Event correlation and detection logic analysis.
- Watchlist integration.
- Azure REST API, PowerShell and Azure CLI.
- Security monitoring through Azure Workbooks.
- SIEM cost management and ingestion optimization.
- Data retention and tier management.
- Data transformation and split ingestion.
- Cloud infrastructure troubleshooting.

### Conclusion

The Microsoft Sentinel Training Lab provided a practical foundation for understanding how security operations teams collect, process, investigate and prioritize security events within a centralized monitoring environment.

The project also involved resolving deployment issues, troubleshooting API requests, handling telemetry ingestion failures and adapting existing training procedures to platform updates.

These challenges strengthened my technical troubleshooting, independent research and cloud security administration skills.

The next phase of my portfolio will focus on independent security investigations, custom detection engineering, threat hunting and incident response using external forensic and security datasets.

---

## References

- [Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Kusto Query Language Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Microsoft Sentinel Platform Updates](https://learn.microsoft.com/en-us/azure/sentinel/whats-new)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
