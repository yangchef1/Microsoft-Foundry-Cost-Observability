# 8. 예산 경고 만들기

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [8. Create the Budget Alert](../en/08-budget-alert.md)

월 예산의 일정 비율에 도달하면 이메일을 보냅니다.

> **Original:** `budget-{team}`, 80% 실제 / 100% 실제 / 100% 예측.

1. 상단 검색창에 **Subscriptions(구독)**를 입력해 **구독 → `catalog` 구독**을 엽니다.
2. 왼쪽 메뉴에서 **비용 관리 → 예산(Budgets)**을 클릭합니다.
3. **+ 추가**를 클릭합니다.
4. **예산 만들기** 화면에서:
   - **범위(Scope):** 상단에 현재 구독이 자동 선택됩니다(그대로 둡니다).
   - **이름:** `budget-catalog`
   - **재설정 기간:** 매월(Monthly)
   - **생성/시작 날짜:** 이번 달 1일(기본값이 보통 맞습니다)
   - **금액:** `100` (USD)
5. 아래쪽 **다음**을 클릭해 **경고 설정(Set alerts)** 화면으로 갑니다. 표에 3개 행을 추가합니다(필요하면 더 추가):

   | 유형 | 예산의 % | 작업 |
   | --- | --- | --- |
   | 실제(Actual) | 80% | 이메일 |
   | 실제(Actual) | 100% | 이메일 |
   | 예측(Forecasted) | 100% | 이메일 |

   - 각 행에서 **유형** 드롭다운으로 **실제/예측**을 고르고 **예산의 %** 상자에 숫자를 입력합니다.
   - 같은 화면 아래쪽 **경고 수신자(이메일)**에 `catalog-team@example.com`을 입력합니다.
   - **만들기**를 클릭합니다.

![구독 검색](../images/08-budget-alert/01-search-subscriptions.png)
![비용 관리 → 예산 → + 추가](../images/08-budget-alert/02-budgets-add.png)
![예산 만들기 — 금액 및 재설정 기간](../images/08-budget-alert/03-create-budget.png)
![경고 설정 — 임계값 및 이메일](../images/08-budget-alert/04-set-alerts.png)

> **시작 날짜 오류**("Start date should not be prior to current month"): 예산 시작 날짜를 이번 달 1일 이후로 유지하세요. 포털 기본값이 보통 맞습니다.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [7. 진단 설정 구성](07-diagnostic-settings.md) | [가이드 목차](README.md) | [9. 비용 대시보드 워크북 만들기](09-cost-dashboard-workbook.md) |
