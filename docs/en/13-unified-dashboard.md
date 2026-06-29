# 13. Deploy the Unified Dashboard (Optional)

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [13. 통합 대시보드 배포](../ko/13-unified-dashboard.md)

A management Workbook that shows data from multiple teams (subscriptions) on one screen.

> **Original:** `infra/unified`, "Unified Cost Dashboard - All Teams".

## 13.1 Collect each team's Log Analytics resource ID

For each team's `law-{team}`, you need its **Resource ID** (a long unique string).

1. In the top search bar, type the workspace name (e.g., `law-catalog`) to open it.
2. On the **Overview** screen, click **JSON View** at the top right (or left menu → **Settings → Properties**).
3. Copy the **Resource ID** value. It has this format:

   ```text
   /subscriptions/<team subscription ID>/resourceGroups/rg-<team>-ai-foundry/providers/Microsoft.OperationalInsights/workspaces/law-<team>
   ```

   - Repeat for every team (`law-catalog`, `law-image`, …) and keep the IDs in a notepad.

![Search law-catalog workspace](../images/13-unified-dashboard/01-search-workspace.png)
![Workspace Overview → JSON View](../images/13-unified-dashboard/02-json-view.png)
![Resource JSON → copy Resource ID](../images/13-unified-dashboard/03-copy-resource-id.png)

## 13.2 Create the management resource group

1. Click the top-right ⚙ → **Directories + subscriptions** (or the subscription filter) and switch to the **management subscription** that will host the integrated dashboard.
2. In the top search bar, open **Resource groups → + Create**: Name `rg-unified-cost-dashboard`, Region East US → **Review + create → Create**.

## 13.3 Create the unified Workbook

1. In the top search bar, open **Azure Monitor → left menu Workbooks → + New** (or create a new workbook inside `rg-unified-cost-dashboard`).
2. As in [9.2](09-cost-dashboard-workbook.md#92-add-the-time-range-parameter), click **+ Add → Add parameter** to add the time range parameter (`TimeRange`).
3. Add panels with **+ Add → Add query**, using the cross-workspace pattern to `union` all team workspaces. The example below is a per-team daily tokens panel. Replace `<LAW_CATALOG_ID>` and `<LAW_IMAGE_ID>` with the resource IDs you copied in 13.1.

- **Visualization:** Bar chart
- **Query file:** [`queries/unified-dashboard/per-team-daily-tokens.kql`](../../queries/unified-dashboard/per-team-daily-tokens.kql)

```kusto
let all_logs = union
  workspace('<LAW_CATALOG_ID>').AzureDiagnostics,
  workspace('<LAW_IMAGE_ID>').AzureDiagnostics;
let all_metrics = union
  workspace('<LAW_CATALOG_ID>').AzureMetrics,
  workspace('<LAW_IMAGE_ID>').AzureMetrics;
let team_tokens = all_metrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| extend team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)
| summarize
    InputTokens = sumif(Total, MetricName == "InputTokens"),
    OutputTokens = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d), team_name;
let team_bytes = all_logs
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize RequestCount = count(), TotalReqBytes = sum(req_bytes), TotalRespBytes = sum(resp_bytes) by bin(TimeGenerated, 1d), team_name;
team_bytes
| join kind=leftouter team_tokens on TimeGenerated, team_name
| extend InputTokens = iff(coalesce(InputTokens, 0.0) > 0, round(InputTokens), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(OutputTokens, 0.0) > 0, round(OutputTokens), round(TotalRespBytes / 18.0))
| project TimeGenerated, team_name, RequestCount, InputTokens, OutputTokens
| order by TimeGenerated desc
```

> The remaining panels (per-model usage table, per-team cost trend, per-team request count, team comparison) follow the same pattern: start with `union workspace(...).AzureDiagnostics` / `union workspace(...).AzureMetrics` and distinguish teams with `team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)`. Wrap the KQL from panels 2·3·4 in [9.3](09-cost-dashboard-workbook.md#93-add-the-5-panels) with the same union header to produce the unified versions.

![Unified workbook with per-team panels](../images/13-unified-dashboard/04-unified-workbook.png)

## 13.4 Save and add new teams

- **Save:** click the top **Save (💾)** icon → title `Unified Cost Dashboard - All Teams`, resource group `rg-unified-cost-dashboard` → **Save**.
- **Add a new team:** open each panel via **Edit**, and add one line `workspace('<new team LAW ID>').AzureDiagnostics` (and `.AzureMetrics`) to that query's `union ...` list, then **Done Editing → Save**.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [12. Generate Traffic & Check the Cost Dashboard](12-generate-traffic.md) | [Guide index](README.md) | [14. Clean Up Resources](14-cleanup.md) |
