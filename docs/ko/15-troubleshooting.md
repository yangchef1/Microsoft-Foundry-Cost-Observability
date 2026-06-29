# 15. 문제 해결

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [15. Troubleshooting](../en/15-troubleshooting.md)

## 모델 배포 실패: InsufficientQuota

해당 지역/SKU의 할당량이 부족합니다. **AI Foundry 관리 센터 → 할당량(Quotas)**에서 사용 가능한 용량을 확인하고, 다른 지역(`westus` 등)이나 **Global Standard** SKU를 선택하거나, 증설을 요청하세요.

## 대시보드에 데이터가 없음

1. API 호출 후 **15분 이상** 기다립니다(로그 수집 지연).
2. [7단계](07-diagnostic-settings.md)의 진단 설정에서 `AzureOpenAIRequestUsage` 로그와 **AllMetrics**가 활성화되어 있고 대상이 `law-{team}`인지 확인합니다.
3. `law-{team} → 로그(Logs)`에서 다음으로 도착 여부를 확인합니다:

   ```kusto
   AzureDiagnostics
   | where Category == "AzureOpenAIRequestUsage"
   | count
   ```

4. 각 워크북 쿼리의 **Log Analytics 작업 영역**이 올바른 `law-{team}`인지 확인합니다.

## 예산 경고 오류: "Start date should not be prior to current month"

예산 시작 날짜를 이번 달 1일 이후로 설정하세요. 포털 기본값이 보통 맞습니다.

## 통합 대시보드가 비어 있음

`union workspace('<ID>').AzureDiagnostics`의 리소스 ID가 올바른지, 그리고 관리 계정이 각 `law-{team}`에 대해 **Log Analytics 읽기 권한자** 권한을 가지고 있는지 확인하세요.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [14. 리소스 정리](14-cleanup.md) | [가이드 목차](README.md) | — |
