# 4. Application Insights 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [4. Create Application Insights](../en/04-application-insights.md)

토큰 수준 텔레메트리를 수집하고 [3단계](03-log-analytics-workspace.md)의 Log Analytics에 연결합니다.

> **Original:** `appi-{team}`, 작업 영역 기반(workspace-based).

1. 상단 검색창에 **Application Insights**를 입력하고 **Application Insights**를 클릭합니다.
2. 왼쪽 상단의 **+ 만들기**를 클릭합니다.
3. **기본(Basics)** 탭에서:
   - **구독 / 리소스 그룹:** `catalog` 구독 / `rg-catalog-ai-foundry`
   - **이름:** `appi-catalog`
   - **지역:** East US
   - **리소스 모드:** **작업 영역 기반(Workspace-based)** 선택(기본값)
   - **Log Analytics 작업 영역:** 드롭다운에서 `law-catalog` 선택([3단계](03-log-analytics-workspace.md)에서 만든 것)
4. **검토 + 만들기 → 만들기**를 클릭합니다.

![Application Insights 검색](../images/04-application-insights/01-search-app-insights.png)
![Application Insights → + 만들기](../images/04-application-insights/02-app-insights-create.png)
![Application Insights 만들기 — 기본 탭(작업 영역 기반)](../images/04-application-insights/03-create-basics.png)
![검토 + 만들기](../images/04-application-insights/04-review-create.png)

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [3. Log Analytics 작업 영역 만들기](03-log-analytics-workspace.md) | [가이드 목차](README.md) | [5. Azure AI Services 만들기](05-azure-ai-services.md) |
