# Step-by-Step Deployment Guide (English)

End-to-end cost observability for Microsoft Foundry / Azure AI Services: per-team API usage logging, token & cost dashboards, budget alerts, and an optional unified multi-team dashboard.

> 🌐 **Language:** **English** · [한국어](../ko/README.md)

## Scenario

This guide uses a **Team = Subscription 1:1 model**. Repeat steps 2–10 once per team, switching to that team's subscription (top-right) each time. The examples use the **catalog** team (region `East US`, model `gpt-4.1-mini`).

> **About the `(Original: …)` notes:** Each step lists the resource name and settings from the original Infrastructure-as-Code so you can map portal clicks back to the code (e.g. `rg-{team}-ai-foundry`). `{team}` is a placeholder — substitute your team name.

## Contents

| # | Step | Per team? |
| --- | --- | --- |
| 1 | [Prerequisites](01-prerequisites.md) | once per subscription |
| 2 | [Create the Resource Group](02-resource-group.md) | ✅ |
| 3 | [Create the Log Analytics Workspace](03-log-analytics-workspace.md) | ✅ |
| 4 | [Create Application Insights](04-application-insights.md) | ✅ |
| 5 | [Create Azure AI Services (Foundry Resource)](05-azure-ai-services.md) | ✅ |
| 6 | [Deploy Models](06-deploy-models.md) | ✅ |
| 7 | [Configure Diagnostic Settings](07-diagnostic-settings.md) | ✅ |
| 8 | [Create the Budget Alert](08-budget-alert.md) | ✅ |
| 9 | [Create the Cost Dashboard Workbook](09-cost-dashboard-workbook.md) | ✅ |
| 10 | [Collect API Keys](10-collect-api-keys.md) | ✅ |
| 11 | [Verify API Keys (Playground)](11-verify-api-keys.md) | — |
| 12 | [Generate Traffic & Check the Cost Dashboard](12-generate-traffic.md) | — |
| 13 | [Deploy the Unified Dashboard (Optional)](13-unified-dashboard.md) | management sub |
| 14 | [Clean Up Resources](14-cleanup.md) | — |
| 15 | [Troubleshooting](15-troubleshooting.md) | — |

## Related folders

- [`queries/`](../../queries/README.md) — reusable KQL for every workbook panel.
- [`docs/images/`](../images/README.md) — screenshots referenced by these steps (shared with the Korean guide).
