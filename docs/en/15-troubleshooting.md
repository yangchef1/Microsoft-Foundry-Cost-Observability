# 15. Troubleshooting

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [15. 문제 해결](../ko/15-troubleshooting.md)

## Model deployment fails: InsufficientQuota

Quota is insufficient for that region/SKU. Check available capacity under **AI Foundry Management center → Quotas**, choose another region (`westus`, etc.) or the **Global Standard** SKU, or request an increase.

## No data in the dashboard

1. Wait **15+ minutes** after API calls (log ingestion delay).
2. In the [step 7](07-diagnostic-settings.md) diagnostic setting, confirm `AzureOpenAIRequestUsage` logs and **AllMetrics** are enabled and the destination is `law-{team}`.
3. In `law-{team} → Logs`, check arrival with:

   ```kusto
   AzureDiagnostics
   | where Category == "AzureOpenAIRequestUsage"
   | count
   ```

4. Confirm each Workbook query's **Log Analytics workspace** is the correct `law-{team}`.

## Budget alert error: "Start date should not be prior to current month"

Set the budget start date on or after the 1st of this month. The Portal default is usually correct.

## The unified dashboard is empty

Verify the resource IDs in `union workspace('<ID>').AzureDiagnostics` are correct, and that the management account has **Log Analytics Reader** permission on each `law-{team}`.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [14. Clean Up Resources](14-cleanup.md) | [Guide index](README.md) | — |
