# 10. API 키 수집

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [10. Collect API Keys](../en/10-collect-api-keys.md)

포털에서 값을 직접 복사합니다.

1. 상단 검색창에 `ai-catalog-eastus`를 입력해 AI Services 리소스를 엽니다.
2. 왼쪽 메뉴 → **리소스 관리 → 키 및 엔드포인트**를 클릭합니다.
3. 다음 값을 복사합니다(각 항목 옆 복사 아이콘 클릭):
   - **엔드포인트:** `https://ai-catalog-eastus.cognitiveservices.azure.com/`
   - **KEY 1**, **KEY 2** — 키는 마스킹되어 있으므로 먼저 **키 표시(Show keys)**를 클릭한 뒤 복사
   - **구독 ID**는 [1.3](01-prerequisites.md#13-리소스-공급자-등록)의 구독 화면이나 리소스 **개요**에서 찾을 수 있습니다.

![ai-catalog-eastus 리소스 검색](../images/10-collect-api-keys/01-search-resource.png)
![키 및 엔드포인트 — 키 표시 / 복사](../images/10-collect-api-keys/02-keys-endpoint.png)

> ⚠️ **보안:** 이 API 키를 파일에 저장하면 평문으로 보관됩니다. 안전한 위치에 두고 절대 Git/공유 드라이브에 커밋하지 마세요. PoC가 끝나면 즉시 폐기하거나 **키 및 엔드포인트 → 키 다시 생성(Regenerate Key)**으로 무효화하세요.

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [9. 비용 대시보드 워크북 만들기](09-cost-dashboard-workbook.md) | [가이드 목차](README.md) | [11. API 키 검증](11-verify-api-keys.md) |
