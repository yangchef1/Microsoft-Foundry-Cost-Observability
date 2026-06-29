# 7. 진단 설정 구성

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [7. Configure Diagnostic Settings](../en/07-diagnostic-settings.md)

AI Services의 요청/응답 및 사용량 로그를 [3단계](03-log-analytics-workspace.md)의 Log Analytics로 보냅니다. 이 단계는 **비용 대시보드의 데이터 원본**이므로, 건너뛰면 대시보드가 비어 있게 됩니다.

> **Original:** `diag-{team}-{region}`.

1. Azure Portal(`ai.azure.com`이 아니라 `portal.azure.com`)로 돌아갑니다. 상단 검색창에 `ai-catalog-eastus`를 입력해 [5단계](05-azure-ai-services.md)의 AI Services 리소스를 엽니다.
2. 왼쪽 메뉴를 스크롤해 **모니터링 → 진단 설정**을 클릭합니다.
3. **+ 진단 설정 추가**를 클릭합니다.
4. **진단 설정 이름** 상자에 `diag-catalog-eastus`를 입력합니다.
5. **로그(Logs)** 영역에서 다음 범주 체크박스를 선택합니다:
   - ☑ **감사 로그(Audit Logs)** (`Audit`)
   - ☑ **요청 및 응답 로그(Request and Response Logs)** (`RequestResponse`)
   - ☑ **Azure OpenAI 요청 사용량(Azure OpenAI Request Usage)** (`AzureOpenAIRequestUsage`)
   > `allLogs`나 "범주 그룹"만 보이면, 위 3개가 포함되도록 그것을 활성화하세요.
6. **메트릭(Metrics)** 영역에서 ☑ **AllMetrics**를 선택합니다.
   > 대시보드의 토큰 수치는 메트릭 `InputTokens`/`OutputTokens`에서 나옵니다. 반드시 활성화하세요.
7. **대상 세부 정보(Destination details)**에서 ☑ **Log Analytics 작업 영역으로 보내기**를 선택하고 다음을 설정합니다:
   - **구독:** `catalog`
   - **작업 영역:** `law-catalog`
8. 상단의 **저장**을 클릭합니다.

![ai-catalog-eastus 리소스 검색](../images/07-diagnostic-settings/01-search-resource.png)
![모니터링 → 진단 설정 → + 추가](../images/07-diagnostic-settings/02-add-diagnostic-setting.png)
![로그 + AllMetrics + 대상 law-catalog](../images/07-diagnostic-settings/03-logs-metrics-destination.png)

> 여러 지역의 경우, 이 단계를 지역별 AI Services마다 반복하되 모두 동일한 `law-{team}`으로 보냅니다.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [6. 모델 배포](06-deploy-models.md) | [가이드 목차](README.md) | [8. 예산 경고 만들기](08-budget-alert.md) |
