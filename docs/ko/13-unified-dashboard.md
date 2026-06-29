# 13. 통합 대시보드 배포(선택)

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [13. Deploy the Unified Dashboard](../en/13-unified-dashboard.md)

여러 팀(구독)의 데이터를 한 화면에 보여주는 관리용 워크북입니다.

> **Original:** `infra/unified`, "Unified Cost Dashboard - All Teams".

## 13.1 각 팀의 Log Analytics 리소스 ID 수집

각 팀의 `law-{team}`마다 **리소스 ID**(길고 고유한 문자열)가 필요합니다.

1. 상단 검색창에 작업 영역 이름(예: `law-catalog`)을 입력해 엽니다.
2. **개요(Overview)** 화면에서 오른쪽 상단의 **JSON 보기(JSON View)**를 클릭합니다(또는 왼쪽 메뉴 → **설정 → 속성**).
3. **리소스 ID** 값을 복사합니다. 형식은 다음과 같습니다:

   ```text
   /subscriptions/<team subscription ID>/resourceGroups/rg-<team>-ai-foundry/providers/Microsoft.OperationalInsights/workspaces/law-<team>
   ```

   - 모든 팀(`law-catalog`, `law-image`, …)에 대해 반복하고 ID를 메모장에 보관합니다.

![law-catalog 작업 영역 검색](../images/13-unified-dashboard/01-search-workspace.png)
![작업 영역 개요 → JSON 보기](../images/13-unified-dashboard/02-json-view.png)
![리소스 JSON → 리소스 ID 복사](../images/13-unified-dashboard/03-copy-resource-id.png)

## 13.2 관리용 리소스 그룹 만들기

1. 오른쪽 상단 ⚙ → **디렉터리 + 구독**(또는 구독 필터)을 클릭해, 통합 대시보드를 호스팅할 **관리 구독**으로 전환합니다.
2. 상단 검색창에서 **리소스 그룹 → + 만들기**를 엽니다: 이름 `rg-unified-cost-dashboard`, 지역 East US → **검토 + 만들기 → 만들기**.

## 13.3 통합 워크북 만들기

1. 상단 검색창에서 **Azure Monitor → 왼쪽 메뉴 통합 문서 → + 새로 만들기**를 엽니다(또는 `rg-unified-cost-dashboard` 안에 새 워크북을 만듭니다).
2. [9.2](09-cost-dashboard-workbook.md#92-시간-범위-매개변수-추가)와 같이 **+ 추가 → 매개변수 추가**를 클릭해 시간 범위 매개변수(`TimeRange`)를 추가합니다.
3. **+ 추가 → 쿼리 추가**로 패널을 추가하되, 모든 팀 작업 영역을 `union`하는 교차 작업 영역 패턴을 사용합니다. 아래 예시는 팀별 일별 토큰 패널입니다. `<LAW_CATALOG_ID>`와 `<LAW_IMAGE_ID>`를 13.1에서 복사한 리소스 ID로 교체하세요.

- **시각화:** Bar chart
- **쿼리 파일:** [`queries/unified-dashboard/per-team-daily-tokens.kql`](../../queries/unified-dashboard/per-team-daily-tokens.kql)

```kusto
let all_logs = union
  workspace('<LAW_CATALOG_ID>').AzureDiagnostics,
  workspace('<LAW_IMAGE_ID>').AzureDiagnostics;
let all_metrics = union
  workspace('<LAW_CATALOG_ID>').AzureMetrics,
  workspace('<LAW_IMAGE_ID>').AzureMetrics;
let team_tokens = all_metrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| extend team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)
| summarize
    InputTokens = sumif(Total, MetricName == "InputTokens"),
    OutputTokens = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d), team_name;
let team_bytes = all_logs
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize RequestCount = count(), TotalReqBytes = sum(req_bytes), TotalRespBytes = sum(resp_bytes) by bin(TimeGenerated, 1d), team_name;
team_bytes
| join kind=leftouter team_tokens on TimeGenerated, team_name
| extend InputTokens = iff(coalesce(InputTokens, 0.0) > 0, round(InputTokens), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(OutputTokens, 0.0) > 0, round(OutputTokens), round(TotalRespBytes / 18.0))
| project TimeGenerated, team_name, RequestCount, InputTokens, OutputTokens
| order by TimeGenerated desc
```

> 나머지 패널(모델별 사용량 표, 팀별 비용 추이, 팀별 요청 수, 팀 비교)도 같은 패턴을 따릅니다: `union workspace(...).AzureDiagnostics` / `union workspace(...).AzureMetrics`로 시작하고 `team_name = extract("resourcegroups/rg-(.*)-ai-foundry", 1, _ResourceId)`로 팀을 구분합니다. [9.3](09-cost-dashboard-workbook.md#93-5개-패널-추가)의 패널 2·3·4 KQL을 동일한 union 헤더로 감싸면 통합 버전이 됩니다.

![팀별 패널이 있는 통합 워크북](../images/13-unified-dashboard/04-unified-workbook.png)

## 13.4 저장 및 새 팀 추가

- **저장:** 상단 **저장(💾)** 아이콘 클릭 → 제목 `Unified Cost Dashboard - All Teams`, 리소스 그룹 `rg-unified-cost-dashboard` → **저장**.
- **새 팀 추가:** 각 패널을 **편집(Edit)**으로 열고 해당 쿼리의 `union ...` 목록에 `workspace('<새 팀 LAW ID>').AzureDiagnostics`(및 `.AzureMetrics`) 한 줄을 추가한 뒤 **편집 완료 → 저장**합니다.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [12. 트래픽 생성 및 비용 대시보드 확인](12-generate-traffic.md) | [가이드 목차](README.md) | [14. 리소스 정리](14-cleanup.md) |
