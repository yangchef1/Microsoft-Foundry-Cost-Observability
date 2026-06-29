# 11. API 키 검증(플레이그라운드)

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [11. Verify API Keys](../en/11-verify-api-keys.md)

코드 없이 포털에서 키/엔드포인트가 동작하는지 확인합니다.

## 옵션 A — Microsoft Foundry 채팅 플레이그라운드 (권장)

1. 새 탭에서 <https://ai.azure.com>을 열고 `ai-catalog-eastus` 프로젝트/리소스를 선택합니다. (오른쪽 상단 **"New Foundry" 토글**이 ON인지 확인하세요.)
2. 상단 내비게이션에서 **Build → Models**(왼쪽 창)로 가서 `gpt-41-mini` 배포를 클릭해 플레이그라운드를 엽니다. (또는 홈 화면에서 **Select model → Test in playground**를 클릭합니다.)
3. 상단 **배포(Deployment)** 드롭다운에 `gpt-41-mini`가 표시되는지 확인합니다.
4. 가운데 입력 상자에 `Hi, please greet me in Korean`을 입력하고 **보내기(▶)**를 클릭합니다.
5. 잠시 후 모델이 응답합니다. 오른쪽 또는 아래쪽에서 토큰 사용량(prompt/completion/total)도 확인하세요.

![Foundry 홈 → Build](../images/11-verify-api-keys/01-foundry-build.png)
![Build → Models — gpt-41-mini 성공](../images/11-verify-api-keys/02-models-succeeded.png)
![채팅 플레이그라운드 응답 + 토큰 사용량](../images/11-verify-api-keys/03-playground-response.png)

> 이 호출은 실제 API 트래픽이므로, [7단계](07-diagnostic-settings.md)의 진단 설정을 통해 로그가 쌓이고 [12단계](12-generate-traffic.md)의 대시보드에 나타납니다.

## 옵션 B — 엔드포인트/키로 REST 테스트 (선택)

브라우저 기반 REST 도구나 Microsoft Foundry의 **View code** 기능으로 동일한 요청을 보냅니다:

```http
POST https://ai-catalog-eastus.cognitiveservices.azure.com/openai/deployments/gpt-41-mini/chat/completions?api-version=2024-12-01-preview
Header:  api-key: <KEY 1>
Header:  Content-Type: application/json
Body:    {"messages":[{"role":"user","content":"Hello, say hi in Korean"}],"max_tokens":50}
```

예상 응답:

```json
"안녕하세요!"
{ "prompt_tokens": 14, "completion_tokens": 4, "total_tokens": 18 }
```

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| [10. API 키 수집](10-collect-api-keys.md) | [가이드 목차](README.md) | [12. 트래픽 생성 및 비용 대시보드 확인](12-generate-traffic.md) |
