# Microsoft Foundry Cost Observability

End-to-end cost observability and FinOps dashboard architecture for **Microsoft Foundry / Azure AI Services**: per-team API usage logging, token & cost dashboards, budget alerts, and an optional unified multi-team dashboard — all built from the Azure Portal, no code required.

> 🌐 **Language / 언어:** **English** · [한국어](README.ko.md)

## What you get

- **Per-team isolation** — each team gets its own subscription, resource group, AI Services resource, and API keys (`Team = Subscription` 1:1).
- **Usage logging** — diagnostic settings route request/response and token usage into a per-team Log Analytics workspace.
- **Cost dashboards** — an Azure Monitor Workbook with 5 panels (token usage, per-model summary, estimated cost, request count, latency).
- **Budget alerts** — email notifications at 80% / 100% actual and 100% forecasted spend.
- **Optional unified dashboard** — one management workbook that unions every team's data.

## Architecture

```mermaid
flowchart LR
    DEV["External developers<br/>(API key only)"]
    subgraph TEAM["Per team = Subscription"]
        AI["Azure AI Services<br/>ai-{team}-{region}"]
        DIAG["Diagnostic Settings<br/>diag-{team}-{region}"]
        LAW["Log Analytics<br/>law-{team}"]
        WB["Cost Dashboard<br/>Workbook"]
        BUD["Budget Alert<br/>budget-{team}"]
    end
    UNI["Unified Cost Dashboard<br/>(all teams, management sub)"]

    DEV -->|API calls| AI
    AI -->|logs & metrics| DIAG
    DIAG --> LAW
    LAW --> WB
    AI -.->|spend| BUD
    LAW --> UNI
```

## Get started

Pick a language and follow the step-by-step guide:

- 📘 **English guide:** [`docs/en/`](docs/en/README.md)
- 📗 **한국어 가이드:** [`docs/ko/`](docs/ko/README.md)

Both guides share the same 15 steps, screenshots, and KQL queries.

| # | Step | English | 한국어 |
| --- | --- | --- | --- |
| 1 | Prerequisites | [en](docs/en/01-prerequisites.md) | [ko](docs/ko/01-prerequisites.md) |
| 2 | Resource Group | [en](docs/en/02-resource-group.md) | [ko](docs/ko/02-resource-group.md) |
| 3 | Log Analytics Workspace | [en](docs/en/03-log-analytics-workspace.md) | [ko](docs/ko/03-log-analytics-workspace.md) |
| 4 | Application Insights | [en](docs/en/04-application-insights.md) | [ko](docs/ko/04-application-insights.md) |
| 5 | Azure AI Services | [en](docs/en/05-azure-ai-services.md) | [ko](docs/ko/05-azure-ai-services.md) |
| 6 | Deploy Models | [en](docs/en/06-deploy-models.md) | [ko](docs/ko/06-deploy-models.md) |
| 7 | Diagnostic Settings | [en](docs/en/07-diagnostic-settings.md) | [ko](docs/ko/07-diagnostic-settings.md) |
| 8 | Budget Alert | [en](docs/en/08-budget-alert.md) | [ko](docs/ko/08-budget-alert.md) |
| 9 | Cost Dashboard Workbook | [en](docs/en/09-cost-dashboard-workbook.md) | [ko](docs/ko/09-cost-dashboard-workbook.md) |
| 10 | Collect API Keys | [en](docs/en/10-collect-api-keys.md) | [ko](docs/ko/10-collect-api-keys.md) |
| 11 | Verify API Keys | [en](docs/en/11-verify-api-keys.md) | [ko](docs/ko/11-verify-api-keys.md) |
| 12 | Generate Traffic | [en](docs/en/12-generate-traffic.md) | [ko](docs/ko/12-generate-traffic.md) |
| 13 | Unified Dashboard (optional) | [en](docs/en/13-unified-dashboard.md) | [ko](docs/ko/13-unified-dashboard.md) |
| 14 | Clean Up | [en](docs/en/14-cleanup.md) | [ko](docs/ko/14-cleanup.md) |
| 15 | Troubleshooting | [en](docs/en/15-troubleshooting.md) | [ko](docs/ko/15-troubleshooting.md) |

## Repository layout

```text
.
├── README.md                  # English landing (this file)
├── README.ko.md               # Korean landing
├── docs/
│   ├── en/                    # English step-by-step guide (01–15 + index)
│   ├── ko/                    # Korean step-by-step guide (01–15 + index)
│   └── images/                # Screenshots, shared by both languages (+ image index)
└── queries/                   # Reusable KQL for the workbook panels
    ├── cost-dashboard/        # Single-team dashboard panels (1–5)
    ├── unified-dashboard/     # Cross-team union panel
    └── verification/          # Log ingestion check
```

## Naming conventions

The guide uses a `{team}` placeholder (examples use `catalog`, region `eastus`).

| Resource | Pattern | Example |
| --- | --- | --- |
| Resource group | `rg-{team}-ai-foundry` | `rg-catalog-ai-foundry` |
| Log Analytics workspace | `law-{team}` | `law-catalog` |
| Application Insights | `appi-{team}` | `appi-catalog` |
| AI Services | `ai-{team}-{region}` | `ai-catalog-eastus` |
| Diagnostic setting | `diag-{team}-{region}` | `diag-catalog-eastus` |
| Budget | `budget-{team}` | `budget-catalog` |
| Model deployment | _(deployment name)_ | `gpt-41-mini` |
| Cost dashboard workbook | `Cost Dashboard - {team}` | `Cost Dashboard - catalog` |
| Unified dashboard RG | `rg-unified-cost-dashboard` | `rg-unified-cost-dashboard` |

## Notes

- **Screenshots are included.** Every step embeds screenshots stored under [`docs/images/`](docs/images/README.md); see that index for the image map.
- **Pricing is illustrative.** The cost estimate query uses example per-1K-token prices; replace them with official pricing for your region/models. See [`queries/README.md`](queries/README.md).
- **Keys are secrets.** Never commit API keys to Git. Regenerate them after a PoC.
