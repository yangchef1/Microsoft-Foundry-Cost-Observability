# 1. 사전 준비

> [Microsoft Foundry 비용 관측 배포 가이드](README.md)의 일부입니다. · English: [1. Prerequisites](../en/01-prerequisites.md)

## 1.1 필요한 권한

| 작업 | 필요한 역할 |
| --- | --- |
| 리소스 생성(RG, AI Services, 모니터링) | 각 팀 구독의 **소유자(Owner)** 또는 **기여자(Contributor)** |
| 예산 생성 | **Cost Management 기여자**(또는 소유자) |
| 진단 설정 / 워크북 | **모니터링 기여자**(기여자에 포함됨) |
| 통합 대시보드 | 관리 구독의 **기여자** + 각 팀 Log Analytics의 **Log Analytics 읽기 권한자** |

### 현재 권한 확인 방법

리소스를 만들기 전에, 계정에 위 역할이 있는지 확인하세요.

1. 상단 검색창에 **Subscriptions(구독)**를 입력하고 **구독**을 클릭한 뒤, 작업할 팀 구독(예: `catalog`)의 이름을 클릭합니다.
2. 구독 왼쪽 메뉴에서 **액세스 제어(IAM)**를 클릭합니다.
3. 상단의 **액세스 확인(Check access)** 버튼을 클릭해 내 계정에 할당된 역할을 봅니다.
   - 여기에 **소유자** 또는 **기여자**가 보이면 리소스를 만들 권한이 충분합니다.
   - 예산(8단계)까지 만들려면 **소유자** 또는 추가로 **Cost Management 기여자**가 필요합니다.
4. (자세히) **역할 할당(Role assignments)** 탭을 클릭하고 검색창에 이름/이메일을 입력하면 부여된 모든 역할을 한눈에 볼 수 있습니다.

> 통합 대시보드(13단계)도 만들 예정이라면, 같은 방법으로 관리 구독의 **기여자**와 각 팀 `law-{team}` 리소스의 **Log Analytics 읽기 권한자**가 있는지 확인하세요.

![구독 액세스 제어(IAM) → 액세스 확인](../images/01-prerequisites/01-iam-check-access.png)
![액세스 확인 — 사용자/그룹 검색](../images/01-prerequisites/02-find-user-group.png)
![역할 할당 탭 — 현재 역할 목록](../images/01-prerequisites/03-role-assignments-list.png)

### 권한이 없을 때 — 역할 할당하기

새 역할을 할당하려면 해당 범위(예: 구독)에서 **소유자** 또는 **사용자 액세스 관리자(User Access Administrator)**여야 합니다. 그렇지 않다면 구독 관리자에게 아래 단계를 요청하세요.

1. 위와 같이 **구독 → 액세스 제어(IAM)**로 이동합니다.
2. 상단에서 **+ 추가 → 역할 할당 추가**를 클릭합니다.
3. **역할(Role)** 탭에서 부여할 역할(예: 기여자, Cost Management 기여자)을 검색·선택하고 아래쪽 **다음**을 클릭합니다.
4. **멤버(Members)** 탭에서 **+ 멤버 선택**을 클릭해 부여 대상 사용자/그룹을 검색·선택한 뒤 **선택 → 다음**을 클릭합니다.
5. **검토 + 할당**을 클릭해 적용합니다. (적용까지 보통 1~2분, 때로는 몇 분 더 걸립니다.)

![+ 추가 → 역할 할당 추가](../images/01-prerequisites/04-add-role-assignment.png)
![역할 탭 — 역할 검색 및 선택](../images/01-prerequisites/05-select-role.png)
![멤버 탭 — 멤버 선택](../images/01-prerequisites/06-select-members.png)
![검토 + 할당](../images/01-prerequisites/07-review-assign.png)

> **Log Analytics 읽기 권한자**처럼 리소스 범위의 역할은 구독이 아니라 해당 리소스(예: `law-catalog`) 자체의 **액세스 제어(IAM)** 화면에서, 동일한 2~5단계로 할당합니다.

> 외부 개발자는 API 키만으로(Entra ID 없이) 접근하므로, AI Services는 **로컬(키) 인증이 켜져 있어야** 합니다([5단계](05-azure-ai-services.md) 참고).

## 1.2 로그인 및 구독 확인

1. 웹 브라우저(Edge, Chrome 등)에서 <https://portal.azure.com>에 접속해 회사/조직 계정으로 로그인합니다.
2. 로그인 후 **홈** 화면에 도착합니다. 화면 상단 중앙에 검색창이 있는지 확인하세요. (거의 모든 단계가 여기서 시작합니다.)
3. 오른쪽 상단의 ⚙(설정) 아이콘을 클릭 → **디렉터리 + 구독**을 선택합니다.
4. 목록에서 팀 구독(예: `catalog`)이 보이는지 확인합니다. 보이지 않으면 상단의 **디렉터리**가 올바른 조직인지 확인하고, 디렉터리를 바꿔야 하면 **전환**을 클릭합니다.
5. 이제부터 리소스를 만들 때마다 화면의 **구독** 드롭다운에서 해당 팀 구독을 선택합니다. (지금 클릭할 것은 없습니다.)

## 1.3 리소스 공급자 등록

리소스를 만들기 전에, 구독이 해당 서비스 유형을 사용할 수 있도록 일치하는 "리소스 공급자"를 켜야 합니다. **팀 구독마다 한 번씩** 수행합니다.

1. 상단 검색창에 **Subscriptions(구독)**를 입력하고 드롭다운에서 **구독**을 클릭합니다.
2. 구독 목록에서 작업할 팀 구독(예: `catalog`)의 이름을 클릭합니다.
3. 왼쪽 메뉴에서 아래로 스크롤해 **설정** 그룹의 **리소스 공급자**를 클릭합니다.
4. 목록 위 검색창에 아래 이름을 하나씩 입력합니다. **상태** 열이 **등록됨(Registered)**이면 그대로 두고, **등록 안 됨(NotRegistered)**이면 해당 행을 클릭한 뒤 상단의 **등록(Register)** 버튼을 클릭합니다.
   - `Microsoft.CognitiveServices`
   - `Microsoft.Insights`
   - `Microsoft.OperationalInsights`
   - `Microsoft.Consumption`
5. 등록에는 1~2분이 걸릴 수 있습니다. 상태가 **등록 중(Registering) → 등록됨(Registered)**으로 바뀌면 완료입니다. (그동안 다른 단계를 진행해도 됩니다.)

![리소스 공급자 — 등록 안 됨 항목 선택 후 등록 클릭](../images/01-prerequisites/08-register-provider.png)
![리소스 공급자 등록됨](../images/01-prerequisites/09-provider-registered.png)

---

| ◀ 이전 | 위로 | 다음 ▶ |
| --- | --- | --- |
| — | [가이드 목차](README.md) | [2. 리소스 그룹 만들기](02-resource-group.md) |
