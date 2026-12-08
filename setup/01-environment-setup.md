Azure Environment Setup

1. Project Overview

This project documents the deployment and use of Microsoft Sentinel in a cloud-based Security Operations Center (SOC) training environment.

The main objective is to develop practical skills in security monitoring, threat hunting, incident investigation, KQL querying, and detection engineering using Microsoft's official Sentinel Training Lab.

Cloud Platform: Microsoft Azure
SIEM: Microsoft Sentinel
Management Portal: Microsoft Defender
Environment: Training / Lab
Deployment Date: December 8, 2026

2. Azure Infrastructure

Resource Group

A dedicated Azure Resource Group was created to organize and manage the lab resources.

Name: rg-sentinel-soc-lab

Purpose: Centralized management of the lab infrastructure.

Log Analytics Workspace

A Log Analytics Workspace was deployed in the France Central region to store and query security telemetry.

Region: France Central

Purpose: Centralized log collection and KQL-based analysis.

Integration: Microsoft Sentinel enabled successfully.

Microsoft Sentinel

Microsoft Sentinel was enabled on the Log Analytics Workspace and connected to the Microsoft Defender portal.

Connection Status: Connected
Workspace Role: Primary

The Microsoft Sentinel free trial was activated on December 8, 2026, with a scheduled expiration of January 8, 2027, at 23:59:59 UTC.

3. Deployment Issues and Troubleshooting

Issue 1 — Workspace Region

Problem: The initial Log Analytics Workspace was created in Spain Central, but it could not be selected for Microsoft Sentinel onboarding.

Resolution: A new Log Analytics Workspace was deployed in France Central, where Sentinel onboarding completed successfully.

Lesson Learned: Verify regional service availability before deploying cloud resources.

Issue 2 — Microsoft Defender Authentication

Problem: Accessing the Microsoft Defender portal resulted in a tenant authentication error. The account was being authenticated against the incorrect tenant.

Resolution: The Microsoft Entra tenant was identified, and access was established using the tenant-specific Defender portal URL.

Lesson Learned: Azure subscriptions, Microsoft Entra tenants, and cloud authentication contexts must be correctly aligned.

4. Next Steps

Deploy the official Microsoft Sentinel Training Lab, verify ingestion of simulated security telemetry, explore the available datasets using KQL, and document detection and investigation exercises.

5. References

Microsoft Sentinel Training Lab — Official GitHub Repository

Microsoft Sentinel Documentation
