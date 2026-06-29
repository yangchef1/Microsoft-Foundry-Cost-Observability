# 9. Create the Cost Dashboard Workbook

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [9. 비용 대시보드 워크북 만들기](../ko/09-cost-dashboard-workbook.md)

Create an Azure Monitor Workbook that visualizes token usage, estimated cost, and per-model statistics.

> **Original:** "Cost Dashboard - {team}", 5 panels.
>
> 💡 The KQL for every panel below is also available as standalone files in [`queries/cost-dashboard/`](../../queries/cost-dashboard) for copy/paste and version control.

## 9.1 Start a new Workbook

1. In the top search bar, type `law-catalog` to open the [step-3](03-log-analytics-workspace.md) Log Analytics workspace.
2. Scroll the left menu and click **Workbooks**.
3. Click **+ New** at the top to open an empty workbook editor.
4. If sample text is present, hover over that block and use **⋯ (three dots) → Remove** to delete it.

![Search law-catalog](../images/09-cost-dashboard-workbook/01-search-workspace.png)
![Workbooks → + New](../images/09-cost-dashboard-workbook/02-workbooks-new.png)
![Remove the sample block (⋯ → Remove)](../images/09-cost-dashboard-workbook/03-remove-sample.png)

## 9.2 Add the time range parameter

This lets the viewer choose the time window the charts display.

1. In the editor, click **+ Add → Add parameter** at the top.
2. On the right, click **+ Add parameter** again to create a new parameter and fill in:
   - **Parameter name:** `TimeRange`
   - **Display name:** Time Range
   - **Parameter type:** Time range picker
   - **Required:** Yes
3. Set the **Default value** to **Last 24 hours**, then click **Save**.
4. Click **Done Editing** to finish the parameter item.

![+ Add → Add parameters](../images/09-cost-dashboard-workbook/04-add-parameter.png)
![TimeRange parameter preview](../images/09-cost-dashboard-workbook/05-timerange-preview.png)
![Parameter settings — Time range picker, Required](../images/09-cost-dashboard-workbook/06-parameter-settings.png)
![TimeRange parameter → Done Editing](../images/09-cost-dashboard-workbook/07-parameter-done.png)

## 9.3 Add the 5 panels

Now add 5 charts one at a time. Repeat the procedure below for each panel, swapping in each panel's KQL and visualization.

**Per-panel procedure (common):**

1. In the editor, click **+ Add → Add query** at the top.
2. Set the dropdowns at the top of the query editor:
   - **Data source:** Logs
   - **Resource type:** Log Analytics
   - **Log Analytics workspace:** `law-catalog`
3. Click the **Time Range** at the top of the query editor → **Set via parameter** → select `TimeRange`.
4. In the **Visualization** dropdown at the top of the query editor, pick the chart type shown for the panel.
5. Click **Done Editing** to add the panel to the workbook.
6. Repeat from step 1 for the next panel.

![+ Add → Add query](../images/09-cost-dashboard-workbook/08-add-query.png)
![Query dropdowns — Logs / law-catalog / TimeRange](../images/09-cost-dashboard-workbook/09-query-dropdowns.png)
![Run query → Done Editing](../images/09-cost-dashboard-workbook/10-query-done.png)

### Panel 1 — Daily token usage (bar chart)

- **Visualization:** select **Bar chart** in the dropdown
- **Query file:** [`queries/cost-dashboard/panel1-daily-token-usage.kql`](../../queries/cost-dashboard/panel1-daily-token-usage.kql)

```kusto
let tokens = AzureMetrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| summarize
    MetricsInput = sumif(Total, MetricName == "InputTokens"),
    MetricsOutput = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d);
let bytes = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize TotalReqBytes = sum(req_bytes), TotalRespBytes = sum(resp_bytes) by bin(TimeGenerated, 1d);
bytes
| join kind=leftouter tokens on TimeGenerated
| extend InputTokens = iff(coalesce(MetricsInput, 0.0) > 0, round(MetricsInput), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(MetricsOutput, 0.0) > 0, round(MetricsOutput), round(TotalRespBytes / 18.0))
| extend TotalTokens = InputTokens + OutputTokens
| project TimeGenerated, InputTokens, OutputTokens, TotalTokens
| order by TimeGenerated desc
```

### Panel 2 — Per-model usage summary (table)

- **Visualization:** select **Grid** in the dropdown
- **Query file:** [`queries/cost-dashboard/panel2-per-model-summary.kql`](../../queries/cost-dashboard/panel2-per-model-summary.kql)

```kusto
let model_reqs = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize
    Requests = count(),
    AvgDurationMs = round(avg(DurationMs), 1),
    TotalReqBytes = sum(req_bytes),
    TotalRespBytes = sum(resp_bytes)
  by model_name;
let total_req = toscalar(model_reqs | summarize sum(TotalReqBytes));
let total_resp = toscalar(model_reqs | summarize sum(TotalRespBytes));
let total_input = toscalar(AzureMetrics | where ResourceProvider == "MICROSOFT.COGNITIVESERVICES" | where MetricName == "InputTokens" | summarize sum(Total));
let total_output = toscalar(AzureMetrics | where ResourceProvider == "MICROSOFT.COGNITIVESERVICES" | where MetricName == "OutputTokens" | summarize sum(Total));
model_reqs
| extend ReqWeight = iff(total_req > 0, TotalReqBytes / total_req, 0.0)
| extend RespWeight = iff(total_resp > 0, TotalRespBytes / total_resp, 0.0)
| extend InputTokens = iff(coalesce(total_input, 0.0) > 0, round(total_input * ReqWeight), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(total_output, 0.0) > 0, round(total_output * RespWeight), round(TotalRespBytes / 18.0))
| extend TotalTokens = InputTokens + OutputTokens
| project model_name, Requests, InputTokens, OutputTokens, TotalTokens, AvgDurationMs
| order by TotalTokens desc
```

### Panel 3 — Estimated cost trend (line chart)

- **Visualization:** select **Line chart** in the dropdown
- **Query file:** [`queries/cost-dashboard/panel3-estimated-cost-trend.kql`](../../queries/cost-dashboard/panel3-estimated-cost-trend.kql)

> ⚠️ The `model_pricing` values are **example prices**. Replace them with official pricing for your region/models before relying on the cost numbers.

```kusto
let model_pricing = datatable(model_name: string, input_per_1k: real, output_per_1k: real) [
    "gpt-4o",             0.0025,  0.01,
    "gpt-4.1-mini",       0.0004,  0.0016,
    "gpt-5.4-mini",       0.0004,  0.0016,
    "o3-mini",            0.0011,  0.0044,
    "text-embedding-3-large", 0.00013, 0.0
];
let hourly_tokens = AzureMetrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| summarize
    InputTokens = sumif(Total, MetricName == "InputTokens"),
    OutputTokens = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d);
let hourly_models = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize TotalRespBytes = sum(resp_bytes), TotalReqBytes = sum(req_bytes), Requests = count() by bin(TimeGenerated, 1d), model_name;
let daily_total_resp = hourly_models | summarize DayTotalResp = sum(TotalRespBytes), DayTotalReq = sum(TotalReqBytes) by TimeGenerated;
hourly_models
| join kind=inner daily_total_resp on TimeGenerated
| join kind=leftouter hourly_tokens on TimeGenerated
| extend Weight = iff(DayTotalResp > 0, TotalRespBytes / DayTotalResp, 0.0)
| extend ReqWeight = iff(DayTotalReq > 0, TotalReqBytes / DayTotalReq, 0.0)
| extend ModelInputTokens = iff(coalesce(InputTokens, 0.0) > 0, InputTokens * ReqWeight, TotalReqBytes / 8.0)
| extend ModelOutputTokens = iff(coalesce(OutputTokens, 0.0) > 0, OutputTokens * Weight, TotalRespBytes / 18.0)
| lookup kind=leftouter model_pricing on model_name
| extend EstCostUSD = round(ModelInputTokens / 1000.0 * coalesce(input_per_1k, 0.001) + ModelOutputTokens / 1000.0 * coalesce(output_per_1k, 0.002), 4)
| project TimeGenerated, model_name, EstCostUSD
| order by TimeGenerated desc
```

### Panel 4 — Daily request count (bar chart)

- **Visualization:** select **Bar chart** in the dropdown
- **Query file:** [`queries/cost-dashboard/panel4-daily-request-count.kql`](../../queries/cost-dashboard/panel4-daily-request-count.kql)

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| summarize RequestCount = count() by bin(TimeGenerated, 1d), model_name
| order by TimeGenerated desc
```

### Panel 5 — Response performance (line chart)

- **Visualization:** select **Line chart** in the dropdown
- **Query file:** [`queries/cost-dashboard/panel5-response-performance.kql`](../../queries/cost-dashboard/panel5-response-performance.kql)

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| summarize
    AvgDurationMs = round(avg(DurationMs), 1),
    P95DurationMs = round(percentile(DurationMs, 95), 1)
  by bin(TimeGenerated, 1d), model_name
| order by TimeGenerated desc
```

## 9.4 Save

1. Once all 5 panels are added, click the **Save (💾)** icon in the top toolbar.
2. In the save dialog, enter:
   - **Title:** `Cost Dashboard - catalog`
   - **Subscription / Resource group:** `catalog` / `rg-catalog-ai-foundry`
   - **Location:** East US
3. Click **Save** (or **Apply**). You can now reopen this workbook from the resource group.

![Log Analytics workspace - law catalog](../images/09-cost-dashboard-workbook/11-workspace.png)
![Save dialog — Cost Dashboard - catalog](../images/09-cost-dashboard-workbook/12-save-dialog.png)

> **Advanced Editor alternative:** Instead of building panels one by one, open **`</>` Advanced Editor** in the toolbar and paste the entire workbook JSON. In that case you must replace the `crossComponentResources` values in the JSON with the resource ID of `law-catalog` (copy it from the workspace → JSON view/properties). The step-by-step visual editor approach is less error-prone and recommended.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [8. Create the Budget Alert](08-budget-alert.md) | [Guide index](README.md) | [10. Collect API Keys](10-collect-api-keys.md) |
