# 11. Verify API Keys (Playground)

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [11. API 키 검증](../ko/11-verify-api-keys.md)

Confirm the keys/endpoint work in the Portal without any code.

## Option A — Microsoft Foundry Chat playground (recommended)

1. In a new tab, open <https://ai.azure.com> and select the `ai-catalog-eastus` project/resource. (Confirm the **"New Foundry" toggle** at the top right is ON.)
2. In the top navigation, go to **Build → Models** (left pane) and click the `gpt-41-mini` deployment to open the playground. (Or, on the home screen, click **Select model → Test in playground**.)
3. Confirm the **Deployment** dropdown at the top shows `gpt-41-mini`.
4. In the center input box, type `Hi, please greet me in Korean` and click **Send (▶)**.
5. After a moment the model responds. Also check the token usage (prompt/completion/total) on the right or bottom.

![Foundry home → Build](../images/11-verify-api-keys/01-foundry-build.png)
![Build → Models — gpt-41-mini Succeeded](../images/11-verify-api-keys/02-models-succeeded.png)
![Chat playground response + token usage](../images/11-verify-api-keys/03-playground-response.png)

> This call is real API traffic, so logs accumulate via the [step 7](07-diagnostic-settings.md) diagnostic setting and appear in the [step 12](12-generate-traffic.md) dashboard.

## Option B — REST test with endpoint/key (optional)

Use a browser-based REST tool or the **View code** feature in Microsoft Foundry to send the equivalent request:

```http
POST https://ai-catalog-eastus.cognitiveservices.azure.com/openai/deployments/gpt-41-mini/chat/completions?api-version=2024-12-01-preview
Header:  api-key: <KEY 1>
Header:  Content-Type: application/json
Body:    {"messages":[{"role":"user","content":"Hello, say hi in Korean"}],"max_tokens":50}
```

Expected response:

```json
"안녕하세요!"
{ "prompt_tokens": 14, "completion_tokens": 4, "total_tokens": 18 }
```

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [10. Collect API Keys](10-collect-api-keys.md) | [Guide index](README.md) | [12. Generate Traffic & Check the Cost Dashboard](12-generate-traffic.md) |
