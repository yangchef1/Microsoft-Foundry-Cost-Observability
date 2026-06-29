# 9. 비용 대시보드 워크북 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [9. Create the Cost Dashboard Workbook](../en/09-cost-dashboard-workbook.md)

토큰 사용량, 예상 비용, 모델별 통계를 시각화하는 Azure Monitor 워크북(Workbook)을 만듭니다.

> **Original:** "Cost Dashboard - {team}", 5개 패널.
>
> 💡 아래 모든 패널의 KQL은 복사/붙여넣기와 버전 관리를 위해 [`queries/cost-dashboard/`](../../queries/cost-dashboard)에 개별 파일로도 제공됩니다.

## 9.1 새 워크북 시작

1. 상단 검색창에 `law-catalog`를 입력해 [3단계](03-log-analytics-workspace.md)의 Log Analytics 작업 영역을 엽니다.
2. 왼쪽 메뉴를 스크롤해 **통합 문서(Workbooks)** 를 클릭합니다.
3. 상단의 **+ 새로 만들기**를 클릭해 빈 워크북 편집기를 엽니다.
4. 샘플 텍스트가 있으면 해당 블록 위에 마우스를 올리고 **⋯(점 3개) → 제거**로 삭제합니다.

![law-catalog 검색](../images/09-cost-dashboard-workbook/01-search-workspace.png)
![통합 문서 → + 새로 만들기](../images/09-cost-dashboard-workbook/02-workbooks-new.png)
![샘플 블록 제거(⋯ → 제거)](../images/09-cost-dashboard-workbook/03-remove-sample.png)

## 9.2 시간 범위 매개변수 추가

뷰어가 차트에 표시할 시간 범위를 선택할 수 있게 합니다.

1. 편집기 상단에서 **+ 추가 → 매개변수 추가**를 클릭합니다.
2. 오른쪽에서 **+ 매개변수 추가**를 다시 클릭해 새 매개변수를 만들고 다음을 입력합니다:
   - **매개변수 이름:** `TimeRange`
   - **표시 이름:** Time Range
   - **매개변수 유형:** 시간 범위 선택기(Time range picker)
   - **필수:** 예
3. **기본값**을 **지난 24시간(Last 24 hours)** 으로 설정한 뒤 **저장**을 클릭합니다.
4. **편집 완료(Done Editing)** 를 클릭해 매개변수 항목을 마칩니다.

![+ 추가 → 매개변수 추가](../images/09-cost-dashboard-workbook/04-add-parameter.png)
![TimeRange 매개변수 미리보기](../images/09-cost-dashboard-workbook/05-timerange-preview.png)
![매개변수 설정 — 시간 범위 선택기, 필수](../images/09-cost-dashboard-workbook/06-parameter-settings.png)
![TimeRange 매개변수 → 편집 완료](../images/09-cost-dashboard-workbook/07-parameter-done.png)

## 9.3 5개 패널 추가

이제 5개 차트를 하나씩 추가합니다. 각 패널의 KQL과 시각화로 바꿔가며 아래 절차를 반복합니다.

**패널별 공통 절차:**

1. 편집기 상단에서 **+ 추가 → 쿼리 추가**를 클릭합니다.
2. 쿼리 편집기 상단 드롭다운을 설정합니다:
   - **데이터 원본:** Logs
   - **리소스 유형:** Log Analytics
   - **Log Analytics 작업 영역:** `law-catalog`
3. 쿼리 편집기 상단의 **Time Range**를 클릭 → **매개변수로 설정(Set via parameter)** → `TimeRange` 선택.
4. 쿼리 편집기 상단의 **시각화(Visualization)** 드롭다운에서 패널에 표시된 차트 유형을 선택합니다.
5. **편집 완료**를 클릭해 패널을 워크북에 추가합니다.
6. 다음 패널을 위해 1단계부터 반복합니다.

![+ 추가 → 쿼리 추가](../images/09-cost-dashboard-workbook/08-add-query.png)
![쿼리 드롭다운 — Logs / law-catalog / TimeRange](../images/09-cost-dashboard-workbook/09-query-dropdowns.png)
![쿼리 실행 → 편집 완료](../images/09-cost-dashboard-workbook/10-query-done.png)

### 패널 1 — 일별 토큰 사용량 (가로 막대형 차트)

- **시각화:** 드롭다운에서 **Bar chart** 선택
- **쿼리 파일:** [`queries/cost-dashboard/panel1-daily-token-usage.kql`](../../queries/cost-dashboard/panel1-daily-token-usage.kql)

```kusto
let tokens = AzureMetrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| summarize
    MetricsInput = sumif(Total, MetricName == "InputTokens"),
    MetricsOutput = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d);
let bytes = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize TotalReqBytes = sum(req_bytes), TotalRespBytes = sum(resp_bytes) by bin(TimeGenerated, 1d);
bytes
| join kind=leftouter tokens on TimeGenerated
| extend InputTokens = iff(coalesce(MetricsInput, 0.0) > 0, round(MetricsInput), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(MetricsOutput, 0.0) > 0, round(MetricsOutput), round(TotalRespBytes / 18.0))
| extend TotalTokens = InputTokens + OutputTokens
| project TimeGenerated, InputTokens, OutputTokens, TotalTokens
| order by TimeGenerated desc
```

### 패널 2 — 모델별 사용량 요약 (표)

- **시각화:** 드롭다운에서 **Grid** 선택
- **쿼리 파일:** [`queries/cost-dashboard/panel2-per-model-summary.kql`](../../queries/cost-dashboard/panel2-per-model-summary.kql)

```kusto
let model_reqs = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize
    Requests = count(),
    AvgDurationMs = round(avg(DurationMs), 1),
    TotalReqBytes = sum(req_bytes),
    TotalRespBytes = sum(resp_bytes)
  by model_name;
let total_req = toscalar(model_reqs | summarize sum(TotalReqBytes));
let total_resp = toscalar(model_reqs | summarize sum(TotalRespBytes));
let total_input = toscalar(AzureMetrics | where ResourceProvider == "MICROSOFT.COGNITIVESERVICES" | where MetricName == "InputTokens" | summarize sum(Total));
let total_output = toscalar(AzureMetrics | where ResourceProvider == "MICROSOFT.COGNITIVESERVICES" | where MetricName == "OutputTokens" | summarize sum(Total));
model_reqs
| extend ReqWeight = iff(total_req > 0, TotalReqBytes / total_req, 0.0)
| extend RespWeight = iff(total_resp > 0, TotalRespBytes / total_resp, 0.0)
| extend InputTokens = iff(coalesce(total_input, 0.0) > 0, round(total_input * ReqWeight), round(TotalReqBytes / 8.0))
| extend OutputTokens = iff(coalesce(total_output, 0.0) > 0, round(total_output * RespWeight), round(TotalRespBytes / 18.0))
| extend TotalTokens = InputTokens + OutputTokens
| project model_name, Requests, InputTokens, OutputTokens, TotalTokens, AvgDurationMs
| order by TotalTokens desc
```

### 패널 3 — 예상 비용 추이 (꺾은선형 차트)

- **시각화:** 드롭다운에서 **Line chart** 선택
- **쿼리 파일:** [`queries/cost-dashboard/panel3-estimated-cost-trend.kql`](../../queries/cost-dashboard/panel3-estimated-cost-trend.kql)

> ⚠️ `model_pricing` 값은 **예시 가격**입니다. 비용 수치를 신뢰하려면 해당 지역/모델의 공식 가격으로 교체하세요.

```kusto
let model_pricing = datatable(model_name: string, input_per_1k: real, output_per_1k: real) [
    "gpt-4o",             0.0025,  0.01,
    "gpt-4.1-mini",       0.0004,  0.0016,
    "gpt-5.4-mini",       0.0004,  0.0016,
    "o3-mini",            0.0011,  0.0044,
    "text-embedding-3-large", 0.00013, 0.0
];
let hourly_tokens = AzureMetrics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where MetricName in ("InputTokens", "OutputTokens")
| summarize
    InputTokens = sumif(Total, MetricName == "InputTokens"),
    OutputTokens = sumif(Total, MetricName == "OutputTokens")
  by bin(TimeGenerated, 1d);
let hourly_models = AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| extend req_bytes = todouble(parse_json(properties_s).requestLength)
| extend resp_bytes = todouble(parse_json(properties_s).responseLength)
| summarize TotalRespBytes = sum(resp_bytes), TotalReqBytes = sum(req_bytes), Requests = count() by bin(TimeGenerated, 1d), model_name;
let daily_total_resp = hourly_models | summarize DayTotalResp = sum(TotalRespBytes), DayTotalReq = sum(TotalReqBytes) by TimeGenerated;
hourly_models
| join kind=inner daily_total_resp on TimeGenerated
| join kind=leftouter hourly_tokens on TimeGenerated
| extend Weight = iff(DayTotalResp > 0, TotalRespBytes / DayTotalResp, 0.0)
| extend ReqWeight = iff(DayTotalReq > 0, TotalReqBytes / DayTotalReq, 0.0)
| extend ModelInputTokens = iff(coalesce(InputTokens, 0.0) > 0, InputTokens * ReqWeight, TotalReqBytes / 8.0)
| extend ModelOutputTokens = iff(coalesce(OutputTokens, 0.0) > 0, OutputTokens * Weight, TotalRespBytes / 18.0)
| lookup kind=leftouter model_pricing on model_name
| extend EstCostUSD = round(ModelInputTokens / 1000.0 * coalesce(input_per_1k, 0.001) + ModelOutputTokens / 1000.0 * coalesce(output_per_1k, 0.002), 4)
| project TimeGenerated, model_name, EstCostUSD
| order by TimeGenerated desc
```

### 패널 4 — 일별 요청 수 (가로 막대형 차트)

- **시각화:** 드롭다운에서 **Bar chart** 선택
- **쿼리 파일:** [`queries/cost-dashboard/panel4-daily-request-count.kql`](../../queries/cost-dashboard/panel4-daily-request-count.kql)

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| summarize RequestCount = count() by bin(TimeGenerated, 1d), model_name
| order by TimeGenerated desc
```

### 패널 5 — 응답 성능 (꺾은선형 차트)

- **시각화:** 드롭다운에서 **Line chart** 선택
- **쿼리 파일:** [`queries/cost-dashboard/panel5-response-performance.kql`](../../queries/cost-dashboard/panel5-response-performance.kql)

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| extend model_name = tostring(parse_json(properties_s).modelName)
| summarize
    AvgDurationMs = round(avg(DurationMs), 1),
    P95DurationMs = round(percentile(DurationMs, 95), 1)
  by bin(TimeGenerated, 1d), model_name
| order by TimeGenerated desc
```

## 9.4 저장

1. 5개 패널을 모두 추가했으면 상단 도구 모음의 **저장(💾)** 아이콘을 클릭합니다.
2. 저장 대화상자에 입력합니다:
   - **제목:** `Cost Dashboard - catalog`
   - **구독 / 리소스 그룹:** `catalog` / `rg-catalog-ai-foundry`
   - **위치:** East US
3. **저장**(또는 **적용**)을 클릭합니다. 이제 이 워크북을 리소스 그룹에서 다시 열 수 있습니다.

![Log Analytics workspace - law catalog](../images/09-cost-dashboard-workbook/11-workspace.png)
![저장 대화상자 — Cost Dashboard - catalog](../images/09-cost-dashboard-workbook/12-save-dialog.png)


> **고급 편집기 대안:** 패널을 하나씩 만드는 대신, 도구 모음에서 **`</>` 고급 편집기(Advanced Editor)** 를 열고 전체 워크북 JSON을 붙여넣을 수 있습니다. 이 경우 JSON의 `crossComponentResources` 값을 `law-catalog`의 리소스 ID로 교체해야 합니다(작업 영역 → JSON 보기/속성에서 복사). 단계별 시각적 편집기 방식이 오류가 적어 권장됩니다.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [8. 예산 경고 만들기](08-budget-alert.md) | [가이드 목차](README.md) | [10. API 키 수집](10-collect-api-keys.md) |
