# 단계별 배포 가이드 (한국어)

Microsoft Foundry / Azure AI Services의 엔드투엔드 비용 관측: 팀별 API 사용량 로깅, 토큰·비용 대시보드, 예산 경고, 그리고 선택적 통합 멀티 팀 대시보드.

> 🌐 **언어:** [English](../en/README.md) · **한국어**

## 시나리오

이 가이드는 **팀 = 구독 1:1 모델**을 사용합니다. 매번 우측 상단에서 해당 팀의 구독으로 전환하면서 2~10단계를 팀마다 한 번씩 반복하세요. 예시는 **catalog** 팀(지역 `East US`, 모델 `gpt-4.1-mini`)을 사용합니다.

> **`(Original: …)` 참고에 대하여:** 각 단계에는 원본 코드형 인프라(Infrastructure-as-Code)의 리소스 이름과 설정이 함께 표기되어 있어, 포털 클릭을 코드로 되짚어 볼 수 있습니다(예: `rg-{team}-ai-foundry`). `{team}`은 자리표시자이므로 팀 이름으로 바꿔 쓰세요.

## 목차

| # | 단계 | 팀마다? |
| --- | --- | --- |
| 1 | [사전 준비](01-prerequisites.md) | 구독마다 한 번 |
| 2 | [리소스 그룹 만들기](02-resource-group.md) | ✅ |
| 3 | [Log Analytics 작업 영역 만들기](03-log-analytics-workspace.md) | ✅ |
| 4 | [Application Insights 만들기](04-application-insights.md) | ✅ |
| 5 | [Azure AI Services(Foundry 리소스) 만들기](05-azure-ai-services.md) | ✅ |
| 6 | [모델 배포](06-deploy-models.md) | ✅ |
| 7 | [진단 설정 구성](07-diagnostic-settings.md) | ✅ |
| 8 | [예산 경고 만들기](08-budget-alert.md) | ✅ |
| 9 | [비용 대시보드 워크북 만들기](09-cost-dashboard-workbook.md) | ✅ |
| 10 | [API 키 수집](10-collect-api-keys.md) | ✅ |
| 11 | [API 키 검증(플레이그라운드)](11-verify-api-keys.md) | — |
| 12 | [트래픽 생성 및 비용 대시보드 확인](12-generate-traffic.md) | — |
| 13 | [통합 대시보드 배포(선택)](13-unified-dashboard.md) | 관리 구독 |
| 14 | [리소스 정리](14-cleanup.md) | — |
| 15 | [문제 해결](15-troubleshooting.md) | — |

## 관련 폴더

- [`queries/`](../../queries/README.md) — 모든 워크북 패널에 사용하는 재사용 가능한 KQL.
- [`docs/images/`](../images/README.md) — 이 단계들이 참조하는 스크린샷(영어 가이드와 공유).
