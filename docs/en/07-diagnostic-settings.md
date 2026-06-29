# 7. Configure Diagnostic Settings

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [7. 진단 설정 구성](../ko/07-diagnostic-settings.md)

Route the AI Services request/response and usage logs to the Log Analytics from [step 3](03-log-analytics-workspace.md). This step is the **data source for the cost dashboard**, so skipping it leaves the dashboard empty.

> **Original:** `diag-{team}-{region}`.

1. Go back to the Azure Portal (`portal.azure.com`, **not** `ai.azure.com`). In the top search bar, type `ai-catalog-eastus` to open the [step-5](05-azure-ai-services.md) AI Services resource.
2. Scroll the left menu and click **Monitoring → Diagnostic settings**.
3. Click **+ Add diagnostic setting**.
4. In the **Diagnostic setting name** box, type `diag-catalog-eastus`.
5. In the **Logs** area, check these category checkboxes:
   - ☑ **Audit Logs** (`Audit`)
   - ☑ **Request and Response Logs** (`RequestResponse`)
   - ☑ **Azure OpenAI Request Usage** (`AzureOpenAIRequestUsage`)
   > If you only see `allLogs` or "category groups", enable that so the 3 above are included.
6. In the **Metrics** area, check ☑ **AllMetrics**.
   > The dashboard's token numbers come from the metrics `InputTokens`/`OutputTokens`. Be sure to enable this.
7. Under **Destination details**, check ☑ **Send to Log Analytics workspace** and set:
   - **Subscription:** `catalog`
   - **Workspace:** `law-catalog`
8. Click **Save** at the top.

![Search ai-catalog-eastus resource](../images/07-diagnostic-settings/01-search-resource.png)
![Monitoring → Diagnostic settings → + Add](../images/07-diagnostic-settings/02-add-diagnostic-setting.png)
![Logs + AllMetrics + destination law-catalog](../images/07-diagnostic-settings/03-logs-metrics-destination.png)

> For multiple regions, repeat this step per regional AI Services, but all send to the same `law-{team}`.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [6. Deploy Models](06-deploy-models.md) | [Guide index](README.md) | [8. Create the Budget Alert](08-budget-alert.md) |
