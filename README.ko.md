# Microsoft Foundry 비용 관측(Cost Observability)

**Microsoft Foundry / Azure AI Services**를 위한 엔드투엔드 비용 관측 및 FinOps 대시보드 아키텍처입니다: 팀별 API 사용량 로깅, 토큰·비용 대시보드, 예산 경고, 그리고 선택적 통합 멀티 팀 대시보드 — 모두 Azure Portal에서, 코드 없이 구성합니다.

> 🌐 **Language / 언어:** [English](README.md) · **한국어**

## 무엇을 얻나요

- **팀별 격리** — 각 팀이 자체 구독, 리소스 그룹, AI Services 리소스, API 키를 가집니다(`팀 = 구독` 1:1).
- **사용량 로깅** — 진단 설정이 요청/응답 및 토큰 사용량을 팀별 Log Analytics 작업 영역으로 보냅니다.
- **비용 대시보드** — 5개 패널(토큰 사용량, 모델별 요약, 예상 비용, 요청 수, 지연 시간)을 가진 Azure Monitor 워크북.
- **예산 경고** — 실제 지출 80% / 100% 및 예측 100%에서 이메일 알림.
- **선택적 통합 대시보드** — 모든 팀의 데이터를 union하는 관리용 워크북 하나.

## 아키텍처

```mermaid
flowchart LR
    DEV["외부 개발자<br/>(API 키만 사용)"]
    subgraph TEAM["팀 = 구독"]
        AI["Azure AI Services<br/>ai-{team}-{region}"]
        DIAG["진단 설정<br/>diag-{team}-{region}"]
        LAW["Log Analytics<br/>law-{team}"]
        WB["비용 대시보드<br/>워크북"]
        BUD["예산 경고<br/>budget-{team}"]
    end
    UNI["통합 비용 대시보드<br/>(전체 팀, 관리 구독)"]

    DEV -->|API 호출| AI
    AI -->|로그 및 메트릭| DIAG
    DIAG --> LAW
    LAW --> WB
    AI -.->|지출| BUD
    LAW --> UNI
```

## 시작하기

언어를 선택하고 단계별 가이드를 따르세요:

- 📘 **English guide:** [`docs/en/`](docs/en/README.md)
- 📗 **한국어 가이드:** [`docs/ko/`](docs/ko/README.md)

두 가이드는 동일한 15단계, 스크린샷, KQL 쿼리를 공유합니다.

| # | 단계 | 한국어 | English |
| --- | --- | --- | --- |
| 1 | 사전 준비 | [ko](docs/ko/01-prerequisites.md) | [en](docs/en/01-prerequisites.md) |
| 2 | 리소스 그룹 | [ko](docs/ko/02-resource-group.md) | [en](docs/en/02-resource-group.md) |
| 3 | Log Analytics 작업 영역 | [ko](docs/ko/03-log-analytics-workspace.md) | [en](docs/en/03-log-analytics-workspace.md) |
| 4 | Application Insights | [ko](docs/ko/04-application-insights.md) | [en](docs/en/04-application-insights.md) |
| 5 | Azure AI Services | [ko](docs/ko/05-azure-ai-services.md) | [en](docs/en/05-azure-ai-services.md) |
| 6 | 모델 배포 | [ko](docs/ko/06-deploy-models.md) | [en](docs/en/06-deploy-models.md) |
| 7 | 진단 설정 | [ko](docs/ko/07-diagnostic-settings.md) | [en](docs/en/07-diagnostic-settings.md) |
| 8 | 예산 경고 | [ko](docs/ko/08-budget-alert.md) | [en](docs/en/08-budget-alert.md) |
| 9 | 비용 대시보드 워크북 | [ko](docs/ko/09-cost-dashboard-workbook.md) | [en](docs/en/09-cost-dashboard-workbook.md) |
| 10 | API 키 수집 | [ko](docs/ko/10-collect-api-keys.md) | [en](docs/en/10-collect-api-keys.md) |
| 11 | API 키 검증 | [ko](docs/ko/11-verify-api-keys.md) | [en](docs/en/11-verify-api-keys.md) |
| 12 | 트래픽 생성 | [ko](docs/ko/12-generate-traffic.md) | [en](docs/en/12-generate-traffic.md) |
| 13 | 통합 대시보드(선택) | [ko](docs/ko/13-unified-dashboard.md) | [en](docs/en/13-unified-dashboard.md) |
| 14 | 리소스 정리 | [ko](docs/ko/14-cleanup.md) | [en](docs/en/14-cleanup.md) |
| 15 | 문제 해결 | [ko](docs/ko/15-troubleshooting.md) | [en](docs/en/15-troubleshooting.md) |

## 저장소 구조

```text
.
├── README.md                  # 영어 랜딩
├── README.ko.md               # 한국어 랜딩(이 파일)
├── docs/
│   ├── en/                    # 영어 단계별 가이드(01–15 + 목차)
│   ├── ko/                    # 한국어 단계별 가이드(01–15 + 목차)
│   └── images/                # 두 언어가 공유하는 스크린샷(+ 이미지 인덱스)
└── queries/                   # 워크북 패널용 재사용 KQL
    ├── cost-dashboard/        # 단일 팀 대시보드 패널(1–5)
    ├── unified-dashboard/     # 팀 간 union 패널
    └── verification/          # 로그 수집 확인
```

## 명명 규칙

가이드는 `{team}` 자리표시자를 사용합니다(예시는 `catalog`, 지역 `eastus`).

| 리소스 | 패턴 | 예시 |
| --- | --- | --- |
| 리소스 그룹 | `rg-{team}-ai-foundry` | `rg-catalog-ai-foundry` |
| Log Analytics 작업 영역 | `law-{team}` | `law-catalog` |
| Application Insights | `appi-{team}` | `appi-catalog` |
| AI Services | `ai-{team}-{region}` | `ai-catalog-eastus` |
| 진단 설정 | `diag-{team}-{region}` | `diag-catalog-eastus` |
| 예산 | `budget-{team}` | `budget-catalog` |
| 모델 배포 | _(배포 이름)_ | `gpt-41-mini` |
| 비용 대시보드 워크북 | `Cost Dashboard - {team}` | `Cost Dashboard - catalog` |
| 통합 대시보드 RG | `rg-unified-cost-dashboard` | `rg-unified-cost-dashboard` |

## 참고

- **스크린샷이 포함되어 있습니다.** 모든 단계의 스크린샷은 [`docs/images/`](docs/images/README.md)에 저장되어 있으며, 이미지 맵은 해당 인덱스를 참고하세요.
- **가격은 예시값입니다.** 비용 추정 쿼리는 1K 토큰당 예시 가격을 사용합니다. 해당 지역/모델의 공식 가격으로 교체하세요. [`queries/README.md`](queries/README.md) 참고.
- **키는 비밀입니다.** API 키를 절대 Git에 커밋하지 마세요. PoC 후에는 키를 다시 생성하세요.
