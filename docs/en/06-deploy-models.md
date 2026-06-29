# 6. Deploy Models

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [6. 모델 배포](../ko/06-deploy-models.md)

Now deploy the actual model in the new Microsoft Foundry portal.

> **Original:** `gpt-4.1-mini`, version `2025-04-14`, SKU `Standard`, capacity `30`.

## Open the Foundry portal

On the resource (from [step 5](05-azure-ai-services.md)), click **Go to Foundry portal** in the top menu bar. (Or open <https://ai.azure.com> in a new tab and select the same resource.)

> The Foundry portal is a different site from the Azure Portal. On first entry a project (e.g., `proj-default`) is auto-selected — confirm it belongs to the `ai-catalog-eastus` resource you just made. ⚠️ Make sure the **"New Foundry" toggle** at the top right is **ON**. This guide follows the new Foundry experience.

![AI Services Overview → Go to Foundry portal](../images/06-deploy-models/01-go-foundry-portal.png)
![Foundry portal — New Foundry toggle ON](../images/06-deploy-models/02-new-foundry-toggle.png)

## Deploy the model

1. In the top navigation, click **Discover**, then click **Models** in the left pane. (Or, on the home screen, click **Select model → Browse models**.)
2. In the model search box, type `gpt-4.1-mini`, click the **gpt-4.1-mini** card, and review the model details.
3. Click **Deploy → Custom settings**. (For a quick default, use **Deploy → Default settings**.)
4. On the deployment settings screen:
   - **Deployment name:** `gpt-41-mini`
     > ⚠️ It's a hyphen, `gpt-41-mini`, **not a dot**. The later verification/dashboard examples use this exact name.
   - **Model version:** `2025-04-14`
   - **Deployment type:** Global Standard
   - **Tokens per Minute Rate Limit (TPM):** 25K
5. Click **Deploy**. When it finishes, you land on the **Playgrounds** screen automatically — confirm the deployment status shows **Succeeded**.
6. (Optional) If you need additional models such as embeddings, repeat steps 1–5 (e.g., `text-embedding-3-large`).

> To see your deployments again, click **Build → Models** (left pane) in the top navigation, or **Use models → View deployments** on the home screen.

![Model catalog — search gpt-4.1-mini](../images/06-deploy-models/03-search-model.png)
![gpt-4.1-mini card → Deploy → Custom settings](../images/06-deploy-models/04-deploy-custom-settings.png)
![Deployment settings (gpt-41-mini, Global Standard)](../images/06-deploy-models/05-deployment-settings.png)
![Playground — deployment Succeeded](../images/06-deploy-models/06-deployment-succeeded.png)

> **InsufficientQuota:** The deployment screen shows available capacity. If short, pick another region/SKU, or request an increase under **Foundry Management center → Quotas**.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [5. Create Azure AI Services](05-azure-ai-services.md) | [Guide index](README.md) | [7. Configure Diagnostic Settings](07-diagnostic-settings.md) |
