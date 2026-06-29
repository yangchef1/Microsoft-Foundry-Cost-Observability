# 4. Create Application Insights

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [4. Application Insights 만들기](../ko/04-application-insights.md)

Collects token-level telemetry and connects to the Log Analytics from [step 3](03-log-analytics-workspace.md).

> **Original:** `appi-{team}`, workspace-based.

1. In the top search bar, type **Application Insights** and click **Application Insights**.
2. Click **+ Create** at the top left.
3. On the **Basics** tab:
   - **Subscription / Resource group:** `catalog` subscription / `rg-catalog-ai-foundry`
   - **Name:** `appi-catalog`
   - **Region:** East US
   - **Resource Mode:** select **Workspace-based** (the default)
   - **Log Analytics Workspace:** select `law-catalog` from the dropdown (from [step 3](03-log-analytics-workspace.md))
4. Click **Review + create → Create**.

![Search Application Insights](../images/04-application-insights/01-search-app-insights.png)
![Application Insights → + Create](../images/04-application-insights/02-app-insights-create.png)
![Create Application Insights — Basics tab (Workspace-based)](../images/04-application-insights/03-create-basics.png)
![Review + create](../images/04-application-insights/04-review-create.png)

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [3. Create the Log Analytics Workspace](03-log-analytics-workspace.md) | [Guide index](README.md) | [5. Create Azure AI Services](05-azure-ai-services.md) |
