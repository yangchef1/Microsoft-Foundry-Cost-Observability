# 5. Create Azure AI Services (Foundry Resource)

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [5. Azure AI Services 만들기](../ko/05-azure-ai-services.md)

The core resource that hosts models and issues API keys (Key1/Key2).

> **Original:** `ai-{team}-{region}-{suffix}`, kind `AIServices`, `S0`, custom subdomain, local (key) auth **ON**.

1. In the top search bar, type **Azure AI services**. Note that there may be no result named exactly "Azure AI services" — in the results list, click **Microsoft Foundry** (the entry whose keywords include "Azure AI services").
2. If you came in from the list, click **+ Create** at the top left to open the wizard. (If you used the link above, you're already on the create screen.)
3. On the **Basics** tab:
   - **Subscription / Resource group:** `catalog` subscription / `rg-catalog-ai-foundry`
   - **Region:** East US
   - **Name:** `ai-catalog-eastus`
     > The name must be **globally unique**. If it says "already in use", append 6 random chars (e.g., `ai-catalog-eastus-a1b2c3`). The endpoint URL then follows that name.
   - **Pricing tier:** Standard **S0**
   - (If a Responsible AI notice or similar checkbox appears, check to agree.)
4. Click **Review + create → Create**, and when done click **Go to resource**.
5. Confirm key auth is on: resource left menu → **Resource Management → Keys and Endpoint**. If you can see **KEY 1 / KEY 2 / Endpoint** values, you're good.

![Search result → Microsoft Foundry](../images/05-azure-ai-services/01-search-foundry.png)
![Microsoft Foundry → Create a resource](../images/05-azure-ai-services/02-create-resource.png)
![Create AI Services — Basics tab](../images/05-azure-ai-services/03-create-basics.png)
![Review + create](../images/05-azure-ai-services/04-review-create.png)
![Deployment complete → Go to resource](../images/05-azure-ai-services/05-deployment-complete.png)
![Keys and Endpoint](../images/05-azure-ai-services/06-keys-endpoint.png)

> **Custom subdomain:** Creating in the Portal sets the subdomain from the resource name automatically, producing an endpoint like `https://ai-catalog-eastus.cognitiveservices.azure.com/`.

> **Multiple regions:** If a team needs multiple regions (e.g., a model only available in some regions), repeat this step per region to add `ai-{team}-{region}` resources. Each issues its own keys.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [4. Create Application Insights](04-application-insights.md) | [Guide index](README.md) | [6. Deploy Models](06-deploy-models.md) |
