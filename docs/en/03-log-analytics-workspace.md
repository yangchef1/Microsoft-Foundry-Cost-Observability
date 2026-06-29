# 3. Create the Log Analytics Workspace

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [3. Log Analytics 작업 영역 만들기](../ko/03-log-analytics-workspace.md)

The central store where API usage logs collect; the cost dashboard reads the data piled up here.

> **Original:** `law-{team}`, pricing `PerGB2018`, 30-day retention.

1. In the top search bar, type **Log Analytics** and click **Log Analytics workspaces**.
2. On the list screen, click **+ Create** at the top left.
3. On the **Basics** tab:
   - **Subscription:** `catalog` subscription
   - **Resource group:** `rg-catalog-ai-foundry` (from [step 2](02-resource-group.md))
   - **Name:** `law-catalog`
   - **Region:** East US
4. Click **Review + create → Create** in turn.
5. When "Your deployment is complete" appears, click **Go to resource**.
6. (Optional) To reduce retention: workspace left menu → **Settings → Usage and estimated costs → Data Retention** at the top → set the slider to **30 days** and click **OK**.

![Search Log Analytics workspaces](../images/03-log-analytics-workspace/01-search-log-analytics.png)
![Log Analytics workspaces → + Create](../images/03-log-analytics-workspace/02-workspaces-create.png)
![Create Log Analytics workspace — Basics tab](../images/03-log-analytics-workspace/03-create-basics.png)
![Review + Create — PerGB2018](../images/03-log-analytics-workspace/04-review-create.png)

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [2. Create the Resource Group](02-resource-group.md) | [Guide index](README.md) | [4. Create Application Insights](04-application-insights.md) |
