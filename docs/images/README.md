# Screenshots / 스크린샷

This folder holds the screenshots referenced by the step-by-step guides in [`docs/en`](../en) and [`docs/ko`](../ko). Images are **language-neutral** and shared by both the English and Korean guides.

이 폴더는 [`docs/en`](../en)과 [`docs/ko`](../ko)의 단계별 가이드에서 참조하는 스크린샷을 보관합니다. 이미지는 **언어 중립적**이며 영어/한국어 가이드가 공유합니다.

> **Status / 상태:** All screenshots are captured and committed under each step folder. The index below maps every image to its step caption.
>
> 모든 스크린샷이 단계별 폴더에 캡처·커밋되어 있습니다. 아래 인덱스는 각 이미지를 단계 캡션과 매핑합니다.

## Naming convention / 명명 규칙

```
docs/images/<NN-section-slug>/imageN.png
```

- `<NN-section-slug>` matches the guide file name (e.g. `02-resource-group`).
- `imageN` uses a single global sequence across the whole guide. Prefer `.png`.
- 폴더명은 가이드 파일명과 동일하게(`02-resource-group` 등), 파일명 `imageN`은 가이드 전체를 관통하는 전역 순번이며 가급적 `.png`를 사용합니다.

## Image index / 이미지 인덱스

Each row is one screenshot included in the guide.

각 행은 가이드에 포함된 스크린샷 1개입니다.

### 01 · Prerequisites / 사전 준비
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `01-prerequisites/01-iam-check-access.png` | Subscription → Access control (IAM) → Check access | 구독 → 액세스 제어(IAM) → 액세스 확인 |
| `01-prerequisites/02-find-user-group.png` | Check access — find the user/group | 액세스 확인 — 사용자/그룹 검색 |
| `01-prerequisites/03-role-assignments-list.png` | Role assignments tab — current roles | 역할 할당 탭 — 현재 역할 목록 |
| `01-prerequisites/04-add-role-assignment.png` | + Add → Add role assignment | + 추가 → 역할 할당 추가 |
| `01-prerequisites/05-select-role.png` | Role tab — search and select the role | 역할 탭 — 역할 검색 및 선택 |
| `01-prerequisites/06-select-members.png` | Members tab — Select members | 멤버 탭 — 멤버 선택 |
| `01-prerequisites/07-review-assign.png` | Review + assign | 검토 + 할당 |
| `01-prerequisites/09-provider-registered.png` | Resource provider Registered | 리소스 공급자 등록됨 |
| `01-prerequisites/08-register-provider.png` | Resource providers — select NotRegistered, click Register | 리소스 공급자 — 등록 안 됨 선택 후 등록 |

### 02 · Resource Group / 리소스 그룹
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `02-resource-group/01-search-resource-groups.png` | Search Resource groups | 리소스 그룹 검색 |
| `02-resource-group/02-resource-groups-create.png` | Resource groups list → + Create | 리소스 그룹 목록 → + 만들기 |
| `02-resource-group/03-create-basics.png` | Create resource group — Basics tab | 리소스 그룹 만들기 — 기본 탭 |

### 03 · Log Analytics Workspace / Log Analytics 작업 영역
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `03-log-analytics-workspace/01-search-log-analytics.png` | Search Log Analytics workspaces | Log Analytics 작업 영역 검색 |
| `03-log-analytics-workspace/02-workspaces-create.png` | Log Analytics workspaces → + Create | Log Analytics 작업 영역 → + 만들기 |
| `03-log-analytics-workspace/03-create-basics.png` | Create Log Analytics workspace — Basics tab | 작업 영역 만들기 — 기본 탭 |
| `03-log-analytics-workspace/04-review-create.png` | Review + Create — PerGB2018 | 검토 + 만들기 — PerGB2018 |

### 04 · Application Insights
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `04-application-insights/01-search-app-insights.png` | Search Application Insights | Application Insights 검색 |
| `04-application-insights/02-app-insights-create.png` | Application Insights → + Create | Application Insights → + 만들기 |
| `04-application-insights/03-create-basics.png` | Create Application Insights — Basics (Workspace-based) | Application Insights 만들기 — 기본(작업 영역 기반) |
| `04-application-insights/04-review-create.png` | Review + create | 검토 + 만들기 |

### 05 · Azure AI Services / Azure AI Services
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `05-azure-ai-services/01-search-foundry.png` | Search result → Microsoft Foundry entry | 검색 결과 → Microsoft Foundry 항목 |
| `05-azure-ai-services/02-create-resource.png` | Microsoft Foundry → Create a resource | Microsoft Foundry → 리소스 만들기 |
| `05-azure-ai-services/03-create-basics.png` | Create AI Services — Basics tab (S0) | AI Services 만들기 — 기본 탭(S0) |
| `05-azure-ai-services/04-review-create.png` | Review + create | 검토 + 만들기 |
| `05-azure-ai-services/05-deployment-complete.png` | Deployment complete → Go to resource | 배포 완료 → 리소스로 이동 |
| `05-azure-ai-services/06-keys-endpoint.png` | Resource Management → Keys and Endpoint | 리소스 관리 → 키 및 엔드포인트 |

### 06 · Deploy Models / 모델 배포
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `06-deploy-models/01-go-foundry-portal.png` | AI Services Overview → Go to Foundry portal | AI Services 개요 → Go to Foundry portal |
| `06-deploy-models/02-new-foundry-toggle.png` | Foundry portal — New Foundry toggle ON | "New Foundry" 토글 ON 상태의 Foundry 포털 |
| `06-deploy-models/03-search-model.png` | Model catalog → search gpt-4.1-mini | 모델 카탈로그 → gpt-4.1-mini 검색 |
| `06-deploy-models/04-deploy-custom-settings.png` | gpt-4.1-mini card → Deploy → Custom settings | gpt-4.1-mini 카드 → Deploy → Custom settings |
| `06-deploy-models/05-deployment-settings.png` | Deployment settings (gpt-41-mini, TPM 25K) | 배포 설정(gpt-41-mini, TPM 25K) |
| `06-deploy-models/06-deployment-succeeded.png` | Deployment status: Succeeded | 배포 상태: 성공 |

### 07 · Diagnostic Settings / 진단 설정
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `07-diagnostic-settings/01-search-resource.png` | Search ai-{team}-{region} resource | ai-{team}-{region} 리소스 검색 |
| `07-diagnostic-settings/02-add-diagnostic-setting.png` | Monitoring → Diagnostic settings → + Add | 모니터링 → 진단 설정 → + 추가 |
| `07-diagnostic-settings/03-logs-metrics-destination.png` | Logs + AllMetrics + Send to law-{team} | 로그 + AllMetrics + law-{team}으로 전송 |

### 08 · Budget Alert / 예산 경고
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `08-budget-alert/01-search-subscriptions.png` | Search Subscriptions | 구독 검색 |
| `08-budget-alert/02-budgets-add.png` | Cost Management → Budgets → + Add | 비용 관리 → 예산 → + 추가 |
| `08-budget-alert/03-create-budget.png` | Create budget — amount/reset period | 예산 만들기 — 금액/재설정 주기 |
| `08-budget-alert/04-set-alerts.png` | Set alerts — 80%/100%/forecast rows + email | 경고 설정 — 80%/100%/예측 행 + 이메일 |

### 09 · Cost Dashboard Workbook / 비용 대시보드 워크북
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `09-cost-dashboard-workbook/01-search-workspace.png` | Search law-{team} | law-{team} 검색 |
| `09-cost-dashboard-workbook/02-workbooks-new.png` | Workbooks → + New (empty editor) | 워크북 → + 새로 만들기(빈 편집기) |
| `09-cost-dashboard-workbook/03-remove-sample.png` | Remove the sample block (⋯ → Remove) | 샘플 블록 제거(⋯ → 제거) |
| `09-cost-dashboard-workbook/04-add-parameter.png` | + Add → Add parameter | + 추가 → 매개변수 추가 |
| `09-cost-dashboard-workbook/05-timerange-preview.png` | TimeRange parameter preview | TimeRange 매개변수 미리보기 |
| `09-cost-dashboard-workbook/06-parameter-settings.png` | Parameter settings — Time range picker, Required | 매개변수 설정 — 시간 범위 선택기, 필수 |
| `09-cost-dashboard-workbook/07-parameter-done.png` | TimeRange parameter → Done Editing | TimeRange 매개변수 → 편집 완료 |
| `09-cost-dashboard-workbook/08-add-query.png` | + Add → Add query | + 추가 → 쿼리 추가 |
| `09-cost-dashboard-workbook/09-query-dropdowns.png` | Query dropdowns — Logs / law-{team} / TimeRange | 쿼리 드롭다운 — Logs / law-{team} / TimeRange |
| `09-cost-dashboard-workbook/10-query-done.png` | Run query → Done Editing | 쿼리 실행 → 편집 완료 |
| `09-cost-dashboard-workbook/11-workspace.png` | Log Analytics workspace - law-{team} | Log Analytics 작업 영역 - law-{team} |
| `09-cost-dashboard-workbook/12-save-dialog.png` | Save dialog — "Cost Dashboard - {team}" | 저장 대화상자 — "Cost Dashboard - {team}" |

### 10 · Collect API Keys / API 키 수집
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `10-collect-api-keys/01-search-resource.png` | Search ai-{team}-{region} resource | ai-{team}-{region} 리소스 검색 |
| `10-collect-api-keys/02-keys-endpoint.png` | Keys and Endpoint — Show keys / copy | 키 및 엔드포인트 — 키 표시 / 복사 |

### 11 · Verify API Keys / API 키 검증
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `11-verify-api-keys/01-foundry-build.png` | Foundry home → Build | Foundry 홈 → Build |
| `11-verify-api-keys/02-models-succeeded.png` | Build → Models — gpt-41-mini Succeeded | Build → Models — gpt-41-mini 성공 |
| `11-verify-api-keys/03-playground-response.png` | Chat playground response + token usage | 채팅 플레이그라운드 응답 + 토큰 사용량 |

### 12 · Generate Traffic / 트래픽 생성
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `12-generate-traffic/01-resource-group-workbook.png` | catalog resource group → Cost Dashboard workbook | catalog 리소스 그룹 → 비용 대시보드 워크북 |
| `12-generate-traffic/02-open-workbook.png` | Workbook overview → Open Workbook | 워크북 개요 → Open Workbook |
| `12-generate-traffic/03-token-usage-panel.png` | Cost Dashboard — token usage panel | 비용 대시보드 — 토큰 사용량 패널 |

### 13 · Unified Dashboard / 통합 대시보드
| Path | Description (EN) | 설명 (KO) |
| --- | --- | --- |
| `13-unified-dashboard/01-search-workspace.png` | Search law-{team} workspace | law-{team} 작업 영역 검색 |
| `13-unified-dashboard/02-json-view.png` | Workspace Overview → JSON View | 작업 영역 개요 → JSON 보기 |
| `13-unified-dashboard/03-copy-resource-id.png` | Resource JSON → copy Resource ID | 리소스 JSON → 리소스 ID 복사 |
| `13-unified-dashboard/04-unified-workbook.png` | Unified workbook with per-team panels | 팀별 패널이 있는 통합 워크북 |
