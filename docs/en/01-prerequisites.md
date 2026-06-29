# 1. Prerequisites

> Part of the [Microsoft Foundry Cost Observability deployment guide](README.md). · 한국어: [1. 사전 준비](../ko/01-prerequisites.md)

## 1.1 Required permissions

| Task | Required role |
| --- | --- |
| Create resources (RG, AI Services, monitoring) | **Owner** or **Contributor** on each team subscription |
| Create budgets | **Cost Management Contributor** (or Owner) |
| Diagnostic settings / Workbooks | **Monitoring Contributor** (included in Contributor) |
| Unified dashboard | **Contributor** on the management subscription + **Log Analytics Reader** on each team's Log Analytics |

### How to check your current permissions

Before creating any resources, confirm your account has the roles above.

1. In the top search bar, type **Subscriptions** and click **Subscriptions**, then click the name of the team subscription you'll work in (e.g., `catalog`).
2. In the subscription's left menu, click **Access control (IAM)**.
3. Click the **Check access** button near the top to see the roles assigned to your account.
   - If you see **Owner** or **Contributor** here, you have enough rights to create resources.
   - To also create the budget (step 8), you need **Owner** or an additional **Cost Management Contributor**.
4. (For detail) Click the **Role assignments** tab and type your name/email in the search box to see every role granted to you at a glance.

> If you'll also build the unified dashboard (step 13), use the same method to confirm you have **Contributor** on the management subscription, and **Log Analytics Reader** on each team's `law-{team}` resource.

![Subscription Access control (IAM) → Check access](../images/01-prerequisites/01-iam-check-access.png)
![Check access — find the user/group](../images/01-prerequisites/02-find-user-group.png)
![Role assignments tab — current roles](../images/01-prerequisites/03-role-assignments-list.png)

### What to do if you don't have permission — assigning a role

To assign a new role, you must be an **Owner** or **User Access Administrator** at that scope (e.g., the subscription). If you don't have that, ask your subscription administrator to follow the steps below.

1. Go to **Subscription → Access control (IAM)** as above.
2. At the top, click **+ Add → Add role assignment**.
3. On the **Role** tab, search for and select the role to grant (e.g., Contributor, Cost Management Contributor) → **Next** at the bottom.
4. On the **Members** tab, click **+ Select members**, search for and pick the user/group to grant, then **Select → Next**.
5. Click **Review + assign** to apply it. (It usually takes 1–2 minutes, sometimes a few more, to take effect.)

![+ Add → Add role assignment](../images/01-prerequisites/04-add-role-assignment.png)
![Role tab — search and select the role](../images/01-prerequisites/05-select-role.png)
![Members tab — Select members](../images/01-prerequisites/06-select-members.png)
![Review + assign](../images/01-prerequisites/07-review-assign.png)

> A resource-scoped role like **Log Analytics Reader** is assigned not on the subscription but from that resource's own **Access control (IAM)** screen (e.g., `law-catalog`), using the same steps 2–5.

> Because external developers access with API keys only (no Entra ID), AI Services must have **local (key) authentication enabled** (see [step 5](05-azure-ai-services.md)).

## 1.2 Sign in and confirm your subscriptions

1. In a web browser (Edge, Chrome, etc.), go to <https://portal.azure.com> and sign in with your work/organization account.
2. After sign-in you land on the **Home** screen. Confirm there is a search bar at the very top center. (Nearly every step starts here.)
3. Click the ⚙ (Settings) icon at the top right → select **Directories + subscriptions**.
4. In the list, confirm the team's subscription (e.g., `catalog`) is visible. If not, check that the **Directory** at the top is the correct organization, and click **Switch** if you need to change directories.
5. From now on, each time you create a resource, pick that team's subscription from the **Subscription** dropdown on the screen. (Nothing to click right now.)

## 1.3 Register resource providers

Before creating resources, you must turn on the matching "resource providers" so the subscription can use those service types. Do this **once per team subscription**.

1. In the top search bar, type **Subscriptions** and click **Subscriptions** in the dropdown.
2. In the subscription list, click the name of the team subscription you'll work in (e.g., `catalog`).
3. In the left menu, scroll down to the **Settings** group and click **Resource providers**.
4. In the search box above the list, type each name below one at a time. If the **Status** column shows **Registered**, leave it; if it shows **NotRegistered**, click that row and then the **Register** button at the top.
   - `Microsoft.CognitiveServices`
   - `Microsoft.Insights`
   - `Microsoft.OperationalInsights`
   - `Microsoft.Consumption`
5. Registration can take 1–2 minutes. When the status goes **Registering → Registered**, it's done. (You can continue with other steps meanwhile.)

![Resource providers — select a NotRegistered provider and click Register](../images/01-prerequisites/08-register-provider.png)
![Resource provider Registered](../images/01-prerequisites/09-provider-registered.png)

---

| ◀ Previous | Up | Next ▶ |
| --- | --- | --- |
| — | [Guide index](README.md) | [2. Create the Resource Group](02-resource-group.md) |
