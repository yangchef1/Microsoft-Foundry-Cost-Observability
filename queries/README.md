# Dashboard Queries / 대시보드 쿼리

Reusable [KQL](https://learn.microsoft.com/azure/data-explorer/kusto/query/) queries used by the Azure Monitor Workbooks in this guide. Each query is also embedded inline in the matching guide step — these files exist so you can copy/paste, diff, or version them independently.

이 가이드의 Azure Monitor 워크북에서 사용하는 재사용 가능한 [KQL](https://learn.microsoft.com/azure/data-explorer/kusto/query/) 쿼리입니다. 각 쿼리는 가이드 단계 안에도 인라인으로 포함되어 있으며, 이 파일들은 복사/붙여넣기·비교·버전 관리를 따로 하기 위해 존재합니다.

## Files / 파일

| File | Panel / 패널 | Visualization | Used in / 사용처 |
| --- | --- | --- | --- |
| [`cost-dashboard/panel1-daily-token-usage.kql`](cost-dashboard/panel1-daily-token-usage.kql) | Daily token usage / 일별 토큰 사용량 | Bar chart | [Step 9](../docs/en/09-cost-dashboard-workbook.md) · [9단계](../docs/ko/09-cost-dashboard-workbook.md) |
| [`cost-dashboard/panel2-per-model-summary.kql`](cost-dashboard/panel2-per-model-summary.kql) | Per-model usage summary / 모델별 사용량 요약 | Grid | [Step 9](../docs/en/09-cost-dashboard-workbook.md) · [9단계](../docs/ko/09-cost-dashboard-workbook.md) |
| [`cost-dashboard/panel3-estimated-cost-trend.kql`](cost-dashboard/panel3-estimated-cost-trend.kql) | Estimated cost trend / 예상 비용 추이 | Line chart | [Step 9](../docs/en/09-cost-dashboard-workbook.md) · [9단계](../docs/ko/09-cost-dashboard-workbook.md) |
| [`cost-dashboard/panel4-daily-request-count.kql`](cost-dashboard/panel4-daily-request-count.kql) | Daily request count / 일별 요청 수 | Bar chart | [Step 9](../docs/en/09-cost-dashboard-workbook.md) · [9단계](../docs/ko/09-cost-dashboard-workbook.md) |
| [`cost-dashboard/panel5-response-performance.kql`](cost-dashboard/panel5-response-performance.kql) | Response performance / 응답 성능 | Line chart | [Step 9](../docs/en/09-cost-dashboard-workbook.md) · [9단계](../docs/ko/09-cost-dashboard-workbook.md) |
| [`unified-dashboard/per-team-daily-tokens.kql`](unified-dashboard/per-team-daily-tokens.kql) | Per-team daily tokens / 팀별 일별 토큰 | Bar chart | [Step 13](../docs/en/13-unified-dashboard.md) · [13단계](../docs/ko/13-unified-dashboard.md) |
| [`verification/request-usage-count.kql`](verification/request-usage-count.kql) | Request usage count / 요청 사용량 카운트 | (count) | [Step 12](../docs/en/12-generate-traffic.md) · [12단계](../docs/ko/12-generate-traffic.md) |

## Notes / 참고

- **Pricing is illustrative.** The `model_pricing` table in `panel3-estimated-cost-trend.kql` uses example USD prices per 1K tokens. Replace them with official pricing for your region/models before treating the cost numbers as accurate.
  **가격은 예시값입니다.** `panel3-estimated-cost-trend.kql`의 `model_pricing` 테이블은 1K 토큰당 예시 USD 가격을 사용합니다. 비용 수치를 정확하게 쓰려면 해당 지역/모델의 공식 가격으로 교체하세요.
- **Single-team vs unified.** `cost-dashboard/` queries run against one team's `law-{team}` workspace. `unified-dashboard/` queries `union` multiple workspaces by Resource ID — replace the `<LAW_*_ID>` placeholders first.
  **단일 팀 vs 통합.** `cost-dashboard/` 쿼리는 한 팀의 `law-{team}` 워크스페이스를 대상으로 실행합니다. `unified-dashboard/` 쿼리는 Resource ID로 여러 워크스페이스를 `union` 하므로 `<LAW_*_ID>` 자리표시자를 먼저 교체해야 합니다.
- **Token fallback.** When the `InputTokens`/`OutputTokens` metrics are missing, the queries approximate tokens from request/response byte sizes (`/ 8.0` and `/ 18.0`). These divisors are heuristics, not exact token counts.
  **토큰 대체 계산.** `InputTokens`/`OutputTokens` 메트릭이 없을 때는 요청/응답 바이트 크기(`/ 8.0`, `/ 18.0`)로 토큰을 근사합니다. 이 나눗셈 값은 추정치이며 정확한 토큰 수가 아닙니다.
