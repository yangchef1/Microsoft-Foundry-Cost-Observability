# 3. Log Analytics 작업 영역 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [3. Create the Log Analytics Workspace](../en/03-log-analytics-workspace.md)

API 사용량 로그가 모이는 중앙 저장소이며, 비용 대시보드는 여기에 쌓인 데이터를 읽습니다.

> **Original:** `law-{team}`, 가격제 `PerGB2018`, 보존 기간 30일.

1. 상단 검색창에 **Log Analytics**를 입력하고 **Log Analytics 작업 영역**을 클릭합니다.
2. 목록 화면에서 왼쪽 상단의 **+ 만들기**를 클릭합니다.
3. **기본(Basics)** 탭에서:
   - **구독:** `catalog` 구독
   - **리소스 그룹:** `rg-catalog-ai-foundry`([2단계](02-resource-group.md)에서 만든 것)
   - **이름:** `law-catalog`
   - **지역:** East US
4. **검토 + 만들기 → 만들기**를 차례로 클릭합니다.
5. "배포가 완료되었습니다"가 나타나면 **리소스로 이동**을 클릭합니다.
6. (선택) 보존 기간을 줄이려면: 작업 영역 왼쪽 메뉴 → **설정 → 사용량 및 예상 비용 → 데이터 보존(Data Retention)**(상단) → 슬라이더를 **30일**로 설정하고 **확인**을 클릭합니다.

![Log Analytics 작업 영역 검색](../images/03-log-analytics-workspace/01-search-log-analytics.png)
![Log Analytics 작업 영역 → + 만들기](../images/03-log-analytics-workspace/02-workspaces-create.png)
![작업 영역 만들기 — 기본 탭](../images/03-log-analytics-workspace/03-create-basics.png)
![검토 + 만들기 — PerGB2018](../images/03-log-analytics-workspace/04-review-create.png)

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [2. 리소스 그룹 만들기](02-resource-group.md) | [가이드 목차](README.md) | [4. Application Insights 만들기](04-application-insights.md) |
