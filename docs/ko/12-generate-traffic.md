# 12. 트래픽 생성 및 비용 대시보드 확인

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [12. Generate Traffic & Check the Cost Dashboard](../en/12-generate-traffic.md)

## 12.1 트래픽 생성

대시보드에 데이터가 보이려면 실제 호출이 필요합니다. [11단계](11-verify-api-keys.md)의 채팅 플레이그라운드에서 메시지를 몇 번 주고받기만 하면 됩니다(질문 5~10개를 시간 간격을 두고 보내면 차트가 더 풍성해집니다).

## 12.2 로그 수집 대기

호출 후, 진단 설정을 통해 로그가 `law-catalog`에 쌓이기까지 약 **5~15분**이 걸립니다. 잠시 기다린 뒤 계속하세요.

## 12.3 대시보드 열기

1. 상단 검색창에 `catalog`를 입력해 리소스 그룹을 엽니다.
2. 리소스 목록에서 **Cost Dashboard - catalog**(워크북)를 클릭합니다.
3. 5개 패널이 보입니다: 일별 토큰 사용량 / 모델별 요약 / 예상 비용 추이 / 일별 요청 수 / 응답 성능.
4. 상단 **Time Range**를 **지난 24시간** 등으로 변경해 데이터를 봅니다. 비어 있으면 몇 분 더 기다린 뒤 새로 고침(↻)하세요.

![catalog 리소스 그룹 → 비용 대시보드 워크북](../images/12-generate-traffic/01-resource-group-workbook.png)
![워크북 개요 → Open Workbook](../images/12-generate-traffic/02-open-workbook.png)
![비용 대시보드 — 토큰 사용량 패널](../images/12-generate-traffic/03-token-usage-panel.png)

## 12.4 (선택) Log Analytics에서 직접 확인

`law-catalog → 로그(Logs)`에서 데이터가 도착했는지 빠르게 확인합니다([`queries/verification/request-usage-count.kql`](../../queries/verification/request-usage-count.kql) 참고):

```kusto
AzureDiagnostics
| where Category == "AzureOpenAIRequestUsage"
| count
```

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [11. API 키 검증](11-verify-api-keys.md) | [가이드 목차](README.md) | [13. 통합 대시보드 배포](13-unified-dashboard.md) |
