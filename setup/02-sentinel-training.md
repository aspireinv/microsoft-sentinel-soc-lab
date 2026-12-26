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

## Current Project Status

**Status: In Progress**

- [x] Initial environment deployment
- [x] Security telemetry ingestion
- [x] Microsoft Threat Intelligence connector integration
- [x] Network reconnaissance analysis
- [x] Statistical baseline analysis
- [x] Okta MFA event investigation
- [x] MFA detection rule analysis and event correlation
- [ ] Threat Intelligence data ingestion validation
- [ ] Completion of the remaining training exercises

The official Microsoft Sentinel training exercises are ongoing.

The current objective is to become familiar with the platform, understand how security detections work, and develop the technical foundations required for independent SOC investigations and detection engineering.

This document will be updated as additional training exercises are completed.

---

## References

- [Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Kusto Query Language Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
