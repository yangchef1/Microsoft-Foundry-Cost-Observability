# 10. Collect API Keys

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [10. API 키 수집](../ko/10-collect-api-keys.md)

In the Portal you copy the values manually.

1. In the top search bar, type `ai-catalog-eastus` to open the AI Services resource.
2. Click left menu → **Resource Management → Keys and Endpoint**.
3. Copy these values (click the copy icon next to each):
   - **Endpoint:** `https://ai-catalog-eastus.cognitiveservices.azure.com/`
   - **KEY 1**, **KEY 2** — keys are masked, so click **Show keys** first, then copy
   - You can find the **Subscription ID** on the subscription screen from [1.3](01-prerequisites.md#13-register-resource-providers) or on the resource **Overview**.

![Search ai-catalog-eastus resource](../images/10-collect-api-keys/01-search-resource.png)
![Keys and Endpoint — Show keys / copy](../images/10-collect-api-keys/02-keys-endpoint.png)

> ⚠️ **Security:** If you store these API keys in a file, the file holds them in plaintext. Keep it in a secure location and never commit it to Git / shared drives. After the PoC, discard it immediately or invalidate via **Keys and Endpoint → Regenerate Key**.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [9. Create the Cost Dashboard Workbook](09-cost-dashboard-workbook.md) | [Guide index](README.md) | [11. Verify API Keys](11-verify-api-keys.md) |
