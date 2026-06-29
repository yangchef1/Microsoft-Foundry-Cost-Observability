# 2. Create the Resource Group

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [2. 리소스 그룹 만들기](../ko/02-resource-group.md)

A resource group is a box that holds one team's resources like a folder. Create this first.

> **Original:** corresponds to `rg-{team}-ai-foundry` in the original code.

1. In the top search bar, type **Resource groups** and click **Resource groups** under Services in the dropdown.
2. The Resource groups list opens. Click the **+ Create** button at the top left.
3. On the **Basics** tab, fill in:
   - **Subscription:** select the `catalog` team subscription from the dropdown
   - **Resource group:** type `rg-catalog-ai-foundry`
   - **Region:** select **(US) East US** from the dropdown
4. Click the **Review + create** button at the bottom.
5. When the green **Validation passed** appears, click **Create**.
6. Shortly after, the top-right 🔔 shows "Resource group created".

![Search Resource groups](../images/02-resource-group/01-search-resource-groups.png)
![Resource groups list → + Create](../images/02-resource-group/02-resource-groups-create.png)
![Create resource group — Basics tab](../images/02-resource-group/03-create-basics.png)

> For every resource you create later, set its **Resource group** field to the `rg-catalog-ai-foundry` you just made.

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| [1. Prerequisites](01-prerequisites.md) | [Guide index](README.md) | [3. Create the Log Analytics Workspace](03-log-analytics-workspace.md) |
