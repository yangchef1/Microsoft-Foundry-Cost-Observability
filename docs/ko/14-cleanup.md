# 14. 리소스 정리

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [14. Clean Up Resources](../en/14-cleanup.md)

PoC가 끝나면 요금이 발생하지 않도록 리소스를 삭제합니다. 가장 간단한 방법은 리소스 그룹 단위 삭제입니다.

1. 상단 검색창에서 **리소스 그룹 → `rg-catalog-ai-foundry`**를 엽니다. 상단의 **리소스 그룹 삭제**를 클릭하고 확인을 위해 리소스 그룹 이름을 입력한 뒤 **삭제**합니다.
2. 팀마다 반복합니다(`rg-image-ai-foundry`, …). 통합 대시보드는 `rg-unified-cost-dashboard`도 삭제합니다.
3. 예산은 리소스 그룹에 속하지 않으므로 별도로 제거합니다: **구독 → 비용 관리 → 예산 → `budget-catalog` → 삭제**.
4. (선택) 키를 외부에 공유했다면, 먼저 리소스의 **키 및 엔드포인트 → 키 다시 생성(Regenerate Key)**으로 무효화하세요.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [13. 통합 대시보드 배포](13-unified-dashboard.md) | [가이드 목차](README.md) | [15. 문제 해결](15-troubleshooting.md) |
