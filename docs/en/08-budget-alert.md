# 8. Create the Budget Alert

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [8. 예산 경고 만들기](../ko/08-budget-alert.md)

Sends an email when a percentage of the monthly budget is reached.

> **Original:** `budget-{team}`, 80% actual / 100% actual / 100% forecasted.

1. In the top search bar, type **Subscriptions** to open **Subscriptions → the `catalog` subscription**.
2. In the left menu, click **Cost Management → Budgets**.
3. Click **+ Add**.
4. On the **Create budget** screen:
   - **Scope:** the current subscription is auto-selected at the top (leave as is).
   - **Name:** `budget-catalog`
   - **Reset period:** Monthly
   - **Creation/Start date:** the 1st of this month (the default is usually correct)
   - **Amount:** `100` (USD)
5. Click **Next** at the bottom to reach the **Set alerts** screen. Add 3 rows to the table (add more rows if needed):

   | Type | % of budget | Action |
   | --- | --- | --- |
   | Actual | 80% | Email |
   | Actual | 100% | Email |
   | Forecasted | 100% | Email |

   - For each row, pick **Actual/Forecasted** in the **Type** dropdown and enter the number in the **% of budget** box.
   - Lower on the same screen, in **Alert recipients (email)**, enter `catalog-team@example.com`.
   - Click **Create**.

![Search Subscriptions](../images/08-budget-alert/01-search-subscriptions.png)
![Cost Management → Budgets → + Add](../images/08-budget-alert/02-budgets-add.png)
![Create budget — amount and reset period](../images/08-budget-alert/03-create-budget.png)
![Set alerts — thresholds and email](../images/08-budget-alert/04-set-alerts.png)

> **Start date error** ("Start date should not be prior to current month"): Keep the start date on or after the 1st of this month. The Portal default is usually correct.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [7. Configure Diagnostic Settings](07-diagnostic-settings.md) | [Guide index](README.md) | [9. Create the Cost Dashboard Workbook](09-cost-dashboard-workbook.md) |
