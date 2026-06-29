# 12. Generate Traffic & Check the Cost Dashboard

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [12. 트래픽 생성 및 비용 대시보드 확인](../ko/12-generate-traffic.md)

## 12.1 Generate traffic

The dashboard needs real calls to show data. Simply exchange several messages in the Chat playground from [step 11](11-verify-api-keys.md) (5–10 questions, spaced out over time, to make the charts look richer).

## 12.2 Wait for log ingestion

After the calls, logs take about **5–15 minutes** to pile up in `law-catalog` via the diagnostic setting. Wait briefly, then continue.

## 12.3 Open the dashboard

1. In the top search bar, type `catalog` to open the resource group.
2. In the resource list, click **Cost Dashboard - catalog** (a workbook).
3. You'll see 5 panels: Daily token usage / Per-model summary / Estimated cost trend / Daily request count / Response performance.
4. Change the top **Time Range** to **Last 24 hours**, etc., to view data. If it's empty, wait a few more minutes and refresh (↻).

![catalog resource group → Cost Dashboard workbook](../images/12-generate-traffic/01-resource-group-workbook.png)
![Workbook overview → Open Workbook](../images/12-generate-traffic/02-open-workbook.png)
![Cost Dashboard — token usage panel](../images/12-generate-traffic/03-token-usage-panel.png)

## 12.4 (Optional) Check directly in Log Analytics

In `law-catalog → Logs`, quickly confirm data has arrived (see [`queries/verification/request-usage-count.kql`](../../queries/verification/request-usage-count.kql)):

```kusto
AzureDiagnostics
| where Category == "AzureOpenAIRequestUsage"
| count
```

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [11. Verify API Keys](11-verify-api-keys.md) | [Guide index](README.md) | [13. Deploy the Unified Dashboard](13-unified-dashboard.md) |
