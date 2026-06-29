# 6. 모델 배포

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [6. Deploy Models](../en/06-deploy-models.md)

이제 새로운 Microsoft Foundry 포털에서 실제 모델을 배포합니다.

> **Original:** `gpt-4.1-mini`, 버전 `2025-04-14`, SKU `Standard`, 용량(capacity) `30`.

## Foundry 포털 열기

리소스([5단계](05-azure-ai-services.md))에서 상단 메뉴 바의 **Go to Foundry portal**을 클릭합니다. (또는 새 탭에서 <https://ai.azure.com>을 열고 같은 리소스를 선택합니다.)

> Foundry 포털은 Azure Portal과 다른 사이트입니다. 처음 들어가면 프로젝트(예: `proj-default`)가 자동 선택됩니다 — 방금 만든 `ai-catalog-eastus` 리소스에 속하는지 확인하세요. ⚠️ 오른쪽 상단의 **"New Foundry" 토글**이 **ON**인지 반드시 확인합니다. 이 가이드는 새 Foundry 환경을 따릅니다.

![AI Services 개요 → Go to Foundry portal](../images/06-deploy-models/01-go-foundry-portal.png)
![Foundry 포털 — New Foundry 토글 ON](../images/06-deploy-models/02-new-foundry-toggle.png)

## 모델 배포

1. 상단 내비게이션에서 **Discover**를 클릭한 뒤 왼쪽 창에서 **Models**를 클릭합니다. (또는 홈 화면에서 **Select model → Browse models**를 클릭합니다.)
2. 모델 검색창에 `gpt-4.1-mini`를 입력하고 **gpt-4.1-mini** 카드를 클릭해 모델 세부 정보를 확인합니다.
3. **Deploy → Custom settings**를 클릭합니다. (빠른 기본값은 **Deploy → Default settings**를 사용합니다.)
4. 배포 설정 화면에서:
   - **배포 이름:** `gpt-41-mini`
     > ⚠️ 점(.)이 아니라 하이픈(-)인 `gpt-41-mini`입니다. 이후 검증/대시보드 예시가 정확히 이 이름을 사용합니다.
   - **모델 버전:** `2025-04-14`
   - **배포 유형:** Global Standard
   - **분당 토큰 속도 제한(TPM):** 25K
5. **Deploy**를 클릭합니다. 완료되면 자동으로 **Playgrounds** 화면으로 이동합니다 — 배포 상태가 **Succeeded(성공)**인지 확인하세요.
6. (선택) 임베딩 등 추가 모델이 필요하면 1~5단계를 반복합니다(예: `text-embedding-3-large`).

> 배포 목록을 다시 보려면 상단 내비게이션에서 **Build → Models**(왼쪽 창)를 클릭하거나, 홈 화면에서 **Use models → View deployments**를 클릭합니다.

![모델 카탈로그 — gpt-4.1-mini 검색](../images/06-deploy-models/03-search-model.png)
![gpt-4.1-mini 카드 → Deploy → Custom settings](../images/06-deploy-models/04-deploy-custom-settings.png)
![배포 설정(gpt-41-mini, Global Standard)](../images/06-deploy-models/05-deployment-settings.png)
![Playground — 배포 성공](../images/06-deploy-models/06-deployment-succeeded.png)

> **InsufficientQuota:** 배포 화면에 사용 가능한 용량이 표시됩니다. 부족하면 다른 지역/SKU를 선택하거나 **Foundry 관리 센터 → 할당량(Quotas)**에서 증설을 요청하세요.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [5. Azure AI Services 만들기](05-azure-ai-services.md) | [가이드 목차](README.md) | [7. 진단 설정 구성](07-diagnostic-settings.md) |
