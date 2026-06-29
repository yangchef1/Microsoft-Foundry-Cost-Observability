# 5. Azure AI Services(Foundry 리소스) 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [5. Create Azure AI Services](../en/05-azure-ai-services.md)

모델을 호스팅하고 API 키(Key1/Key2)를 발급하는 핵심 리소스입니다.

> **Original:** `ai-{team}-{region}-{suffix}`, 종류(kind) `AIServices`, `S0`, 사용자 지정 하위 도메인, 로컬(키) 인증 **ON**.

1. 상단 검색창에 **Azure AI services**를 입력합니다. 정확히 "Azure AI services"라는 결과가 없을 수 있는데, 이 경우 결과 목록에서 **Microsoft Foundry**("Azure AI services"를 키워드로 포함하는 항목)를 클릭합니다.
2. 목록에서 들어왔다면 왼쪽 상단의 **+ 만들기**를 클릭해 마법사를 엽니다. (위 링크로 들어왔다면 이미 만들기 화면입니다.)
3. **기본(Basics)** 탭에서:
   - **구독 / 리소스 그룹:** `catalog` 구독 / `rg-catalog-ai-foundry`
   - **지역:** East US
   - **이름:** `ai-catalog-eastus`
     > 이름은 **전역적으로 고유**해야 합니다. "이미 사용 중"이라고 나오면 임의의 6자를 덧붙이세요(예: `ai-catalog-eastus-a1b2c3`). 그러면 엔드포인트 URL도 그 이름을 따릅니다.
   - **가격 책정 계층:** Standard **S0**
   - (책임 있는 AI 고지 또는 유사한 체크박스가 나오면 동의에 체크합니다.)
4. **검토 + 만들기 → 만들기**를 클릭하고, 완료되면 **리소스로 이동**을 클릭합니다.
5. 키 인증이 켜져 있는지 확인합니다: 리소스 왼쪽 메뉴 → **리소스 관리 → 키 및 엔드포인트**. **KEY 1 / KEY 2 / 엔드포인트** 값이 보이면 정상입니다.

![검색 결과 → Microsoft Foundry](../images/05-azure-ai-services/01-search-foundry.png)
![Microsoft Foundry → 리소스 만들기](../images/05-azure-ai-services/02-create-resource.png)
![AI Services 만들기 — 기본 탭](../images/05-azure-ai-services/03-create-basics.png)
![검토 + 만들기](../images/05-azure-ai-services/04-review-create.png)
![배포 완료 → 리소스로 이동](../images/05-azure-ai-services/05-deployment-complete.png)
![키 및 엔드포인트](../images/05-azure-ai-services/06-keys-endpoint.png)

> **사용자 지정 하위 도메인:** 포털에서 만들면 리소스 이름으로부터 하위 도메인이 자동 설정되어 `https://ai-catalog-eastus.cognitiveservices.azure.com/` 같은 엔드포인트가 생성됩니다.

> **여러 지역:** 한 팀이 여러 지역이 필요하면(예: 일부 지역에서만 제공되는 모델), 이 단계를 지역마다 반복해 `ai-{team}-{region}` 리소스를 추가합니다. 각각 자체 키를 발급합니다.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [4. Application Insights 만들기](04-application-insights.md) | [가이드 목차](README.md) | [6. 모델 배포](06-deploy-models.md) |
