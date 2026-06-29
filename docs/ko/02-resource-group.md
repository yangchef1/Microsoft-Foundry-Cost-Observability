# 2. 리소스 그룹 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [2. Create the Resource Group](../en/02-resource-group.md)

리소스 그룹은 한 팀의 리소스를 폴더처럼 담는 상자입니다. 가장 먼저 만듭니다.

> **Original:** 원본 코드의 `rg-{team}-ai-foundry`에 해당합니다.

1. 상단 검색창에 **Resource groups(리소스 그룹)**를 입력하고 드롭다운의 Services 아래 **리소스 그룹**을 클릭합니다.
2. 리소스 그룹 목록이 열립니다. 왼쪽 상단의 **+ 만들기** 버튼을 클릭합니다.
3. **기본(Basics)** 탭에서 다음을 입력합니다:
   - **구독:** 드롭다운에서 `catalog` 팀 구독을 선택
   - **리소스 그룹:** `rg-catalog-ai-foundry` 입력
   - **지역:** 드롭다운에서 **(US) East US** 선택
4. 아래쪽 **검토 + 만들기** 버튼을 클릭합니다.
5. 녹색 **유효성 검사 통과(Validation passed)**가 나타나면 **만들기**를 클릭합니다.
6. 잠시 후 오른쪽 상단 🔔에 "리소스 그룹이 생성됨"이 표시됩니다.

![리소스 그룹 검색](../images/02-resource-group/01-search-resource-groups.png)
![리소스 그룹 목록 → + 만들기](../images/02-resource-group/02-resource-groups-create.png)
![리소스 그룹 만들기 — 기본 탭](../images/02-resource-group/03-create-basics.png)

> 이후 만드는 모든 리소스의 **리소스 그룹** 필드에는 방금 만든 `rg-catalog-ai-foundry`를 지정하세요.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [1. 사전 준비](01-prerequisites.md) | [가이드 목차](README.md) | [3. Log Analytics 작업 영역 만들기](03-log-analytics-workspace.md) |
