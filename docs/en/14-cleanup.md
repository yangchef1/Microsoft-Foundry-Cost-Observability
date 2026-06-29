# 14. Clean Up Resources

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [14. 리소스 정리](../ko/14-cleanup.md)

When the PoC is done, delete resources to avoid charges. The simplest approach is deleting by resource group.

1. In the top search bar, open **Resource groups → `rg-catalog-ai-foundry`**. Click **Delete resource group** at the top, type the resource group name to confirm, then **Delete**.
2. Repeat per team (`rg-image-ai-foundry`, …). For the unified dashboard, also delete `rg-unified-cost-dashboard`.
3. Budgets don't belong to a resource group, so remove them separately: **Subscription → Cost Management → Budgets → `budget-catalog` → Delete**.
4. (Optional) If you shared keys externally, invalidate them first via the resource's **Keys and Endpoint → Regenerate Key**.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [13. Deploy the Unified Dashboard](13-unified-dashboard.md) | [Guide index](README.md) | [15. Troubleshooting](15-troubleshooting.md) |
