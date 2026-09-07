## CI 파이프라인 설계

#### 문제 정의

서비스 개발이 활발히 진행되면서 코드가 자주 변경된다.

이미 코드를 통합했는데 빌드가 실패하거나, 테스트하지 않은 신뢰성 없는 코드가 배포용 브랜치에 반영되는 등의 문제 상황은 우리 서비스에 치명적이다.

초기 스타트업으로서 사용자들의 신뢰를 얻어야 하는 시점에서 실패로 인한 서비스 중단은 치명적이므로, 가능한 안정적인 서비스를 제공할 수 있도록 CI 전략을 설계해야 한다.

이를 위해 빠르고 편한 배포의 자동화도 중요한 판단 지점이지만, 테스트가 매우 중요할 것으로 보인다.


>CI: 개발자가 자주 코드를 통합하더라도 서비스가 지속적으로 배포 가능한 상태를 유지하기 위한 기본적인 자동화
>
>최종 산출물은 Backend·AI의 Docker Image와 Frontend의 정적 Artifact이므로,
>
>**Source Code → Test → Build → 배포 결과물**이 하나의 일관된 흐름으로 연결되어야 한다.
>
>또한 E2E 테스트에서 검증한 결과물과 실제 운영에 배포하는 결과물이 달라지지 않도록 결과물을 한 번만 빌드하고, 동일한 Image Digest와 Frontend Artifact를 테스트 및 운영 환경에서 사용한다.


**현재 구조 및 배포 상황**

- Frontend, Backend, AI, Cloud가 각각 별도의 Repository로 구성
- Frontend는 정적 Artifact를 Cloudflare에 배포
- Backend와 AI는 Docker Image를 생성하여 각각의 EC2에 배포
- Backend와 AI 이미지는 Amazon ECR에 저장
- Backend, AI, MySQL, S3가 정상적으로 연동되어야 핵심 기능이 동작
- 각 저장소의 코드는 독립적으로 변경되지만 하나의 서비스로 함께 동작하므로, 저장소별 검증과 결과물을 조합했을 때의 통합 검증이 모두 필요

---

### 1. CI 도구

다양한 CI 도구들이 있지만 가장 많이 사용되는 것들은 다음과 같다.

- GitHub Actions
- Jenkins
- GitLab CI

| 구분 | Jenkins | GitLab CI (Runner) | GitHub Actions |
| --- | --- | --- | --- |
| 소속 | 독립 서버 | GitLab 내장 | GitHub 내장 |
| 실행 주체 | Jenkins 서버 | Runner | GitHub Runner |
| 서버 구축 | 필수 | Runner 설치 필요 | 불필요 |
| 온프레미스 | 매우 강함 | 강함 | 보통 |
| 난이도 | 높음 | 중간 | 낮음 |

출처: [Jenkins vs GitLab CI/CD vs GitHub Actions](https://velog.io/@jiho920/DevOps-CICD-3대장-실행-구조-비교-Jenkins-vs-GitLab-CICD-vs-GitHub-Actions)

출처: [API 팀을 위한 CI 도구](https://apidog.com/kr/blog/best-continuous-integration-tools-api-teams/)

⇒ 우리는 현재 서비스의 안정성과 장애 영향 제한 등을 첫 번째 선택 기준으로 두고 있지만, CI 도구의 차이로 이것들이 크게 달라지지는 않는다. 다음 기준인 ‘현재 팀이 운영 가능한 구조, 그리고 빠른 개발 및 배포에 적합한 구조’에 맞는 CI 도구의 선택이 필요할 것으로 보인다.

⇒ 이러한 기준으로 봤을 때 현재 서비스는 온프레미스가 아닌 클라우드 환경으로 구성되어 있다. 또한 초기 스타트업이 빠르게 개발하고 테스트하여 코드를 통합하는 과정이 반복되기 때문에 구축 난이도가 낮고, 별도의 CI 서버를 구축하지 않아도 되며, 기존 GitHub 저장소 및 PR과 연동할 수 있는 GitHub Actions를 사용하는 것이 타당하다.

1. 서비스의 모든 소스코드가 GitHub에 저장되어 있어 기존 개발 과정과 연동하기 쉽다.
2. 팀에서 가장 잘 다룰 수 있고 기존 사용 경험이 있다.

**⇒ GitHub Actions 사용**

---

### 2. CI Trigger 정책

우리가 중요하게 생각한 것은 첫번째로 안정적인 버전일 때만 최종 배포 (서비스 오류나 실패, 그로 인한 중단이나 신뢰성 저하를 방지), 그러면서 빠른 개발, 배포를 위한 자동화이다.

(매번 반복작업이나 수동 작업으로 인한 실수 가능성이나 시간 낭비 줄이기)

→ 이에 따른 현재 우리의 Github 브랜치 전략

- 각 저장소(Front, Back, AI) 내 개발용 feat 브랜치들
- 각 저장소(Front, Back, AI) 내 개발 통합 및 배포 후보용 dev 브랜치
- Cloud 저장소 main 브랜치: 전체 통합 E2E 및 운영 배포 Workflow 관리

→ 실제 운영 버전 조합: Cloud Workflow의 배포 기록으로 관리


#### CI 는 정확히 어떤 브랜치에서, 어떤 상황에, 어떤 트리거가 필요한가

#### 트리거 정책

| Trigger | 실행 내용 | 실패 시 처리 |
| --- | --- | --- |
| 각 저장소 `pull_request: feat → dev` | Lint, 정적 검사, Unit·Integration Test, App Build, App Smoke Test | `dev` 병합 차단 |
| Backend·AI `push → dev` | Docker Image Build → Container Smoke Test → Image Scan → ECR Push | 테스트 또는 검사 실패 시 ECR Push 및 배포 차단 |
| Frontend `push → dev` | 정적 Artifact Build → Preview Smoke Test → Artifact 보관 | 테스트 실패 시 Artifact 보관 및 배포 차단 |
| 결과물 생성 Workflow 성공 | Cloud 저장소에 `repository_dispatch` 이벤트 전송 | Cloud 통합 테스트 실행 안 함 |
| Cloud `repository_dispatch` | 최신 FE·BE·AI 결과물을 테스트 환경에 배포하고 E2E 실행 | 운영 배포 차단 및 기존 버전 유지 |
| Cloud `repository_dispatch`에서 E2E 성공 | 검증한 동일 결과물을 운영 환경에 자동 배포 | 실패 시 기존 운영 버전 유지 |
| `workflow_dispatch` | 특정 배포 필요 시 수동 재실행 | 기존 운영 버전 유지 |

- PR 전용 Trigger
  - dev 대상 PR에서만 실행되고, 새 Push가 들어오면 이전 실행을 취소
  - 모든 브랜치 Push마다 CI를 실행하지 않고, 열린 PR의 최신 Commit만 검증하는 방식
  - 짧은 MVP 기간 중복 빌드 감소

#### 테스트

우리 서비스는 안정성을 최우선으로 하기 때문에 CI 과정에서 테스트가 매우 중요하다.

서비스: 사용자의 매출 데이터를 분석하여 운영 솔루션을 제공 → 단순히 애플리케이션이 실행되는 것뿐 아니라 다음 사항을 보장해야 함

- 잘못된 코드가 기존 기능을 깨뜨리지 않는가
- 매출 데이터가 정확하게 저장되고 분석되는가
- 다른 사용자의 매장 데이터가 노출되지 않는가
- 프론트, 백, AI 간 요청과 응답이 정상적으로 연결되는가
- 분석 실패나 재시도 과정에서 데이터가 중복 저장되지 않는가
- 실제 사용자 핵심 흐름이 배포 환경에서도 정상적으로 동작하는가

모든 테스트를 한 번에 실행하면 실패 지점을 파악하기 어렵고 문제 해결이 늦어질 수 있으므로, 브랜치와 배포 단계에 따라 테스트 범위를 작게 나눈다.

| 테스트 | 확인 대상 | 실행 시점 |
| --- | --- | --- |
| Unit Test | 개별 함수와 비즈니스 로직 검증 | `PR → dev` |
| Integration Test | 애플리케이션과 DB·스토리지 등 일부 구성 요소의 연동 | `PR → dev` |
| Application Smoke Test | 애플리케이션 Build 결과의 실행 가능 여부 → 기능 검증이 아닌, 실행에 대한 문제 찾기 및 검증 | `PR → dev` |
| Container Smoke Test | 생성한 Backend·AI Docker Image의 실행 가능 여부 | `push → dev`, ECR Push 전 |
| Preview Smoke Test | 생성한 Frontend 정적 Artifact의 실행 가능 여부 | `push → dev`, Artifact 보관 전 |
| E2E Test | Frontend·Backend·AI를 연결한 전체 사용자 흐름 | 결과물 생성 후 Cloud Workflow |
| 배포 후 Health Check | 운영 환경에서 새 버전이 정상 실행되는지 | 운영 배포 직후 |

---

### 3. CI Pipeline

// 이미지 추가 필요

---

### 4. 배포 결과물 관리 전략

E2E에서 검증한 결과물과 실제 운영에 배포하는 결과물이 달라지는 것을 방지하기 위해, `dev` 병합 후 결과물을 한 번만 생성하고 테스트 환경과 운영 환경에서 동일하게 사용한다.

#### 1. Backend, AI Docker Image

Backend와 AI는 `dev` 병합 후 Docker Image를 생성한다. 생성한 Image로 Container Smoke Test와 Image Scan을 수행하고, 모든 검사를 통과한 경우에만 Amazon ECR에 저장한다.

| 항목 | 정책 |
| --- | --- |
| Registry | Amazon ECR |
| Repository | Backend, AI 각각 분리 - 서비스별 이미지와 배포 이력을 구분 |
| 생성 시점 | PR 검증을 통과한 코드만 사용하기 위해 `dev` 머지 후 생성 |
| ECR Push 시점 | Container Smoke Test와 Image Scan 성공 후 |
| Image Tag | `<full-commit-sha>`: 이미지를 생성한 소스코드를 추적 |
| 배포 기준 | ECR Image Digest: 테스트한 실제 이미지를 운영에서 쓸 수 있도록 고정 |
| `latest` | 운영 배포 기준으로 사용하지 않음 |
| 태그 덮어쓰기 | 기존 Commit SHA 태그 덮어쓰기 금지: 동일 태그가 다른 이미지를 가리키지 않도록 |
| E2E 이후 | 재빌드하지 않고 동일 Image 사용: 검증 결과와 운영 결과물의 차이 방지 |
| 이미지 정리 | 사용하지 않는 이미지는 14일 후 삭제: 불필요한 저장 공간 사용을 줄이기 |
| 롤백 대상 | 현재 운영 이미지와 직전 2회 성공 이미지 보존: 장애 발생 시 복구 |

```text
소스 추적: backend:<commit-sha>
실제 배포: backend@sha256:<image-digest>
```

- Commit SHA는 어떤 코드로 이미지를 생성했는지 확인하기 위해 사용한다.
- Image Digest는 실제 이미지 내용을 식별하는 값으로, 테스트 환경과 운영 환경에 같은 이미지가 배포됐는지 확인하기 위해 사용한다.

Cloud Workflow는 E2E에 사용할 Image Digest를 고정하고, 테스트에 성공하면 동일한 Digest의 이미지를 운영 환경에 배포한다.

---

#### 2. Frontend 정적 Artifact

Frontend는 `dev` 병합 후 정적 파일을 빌드한다. 생성한 Artifact로 Preview Smoke Test를 수행하고, 테스트를 통과한 경우에만 배포용 Artifact로 보관한다.

| 항목 | 정책 |
| --- | --- |
| 생성 시점 | `dev` 병합 후 |
| Artifact 보관 시점 | Preview Smoke Test 성공 후 |
| 식별 기준 | 소스 Commit SHA |
| 테스트 배포 | Preview Smoke Test를 통과한 정적 Artifact 사용 |
| 운영 배포 | E2E를 통과한 동일 Artifact 사용 |
| E2E 이후 | 재빌드하지 않음 |
| 배포 방식 | CI에서 생성한 Artifact를 Cloudflare에 직접 배포 |
| 롤백 대상 | 현재 운영 Artifact와 직전 2회 성공 Artifact 보존 |

```text
Frontend dev 병합
→ 의존성 설치 및 테스트
→ 정적 Artifact 생성
→ Preview Smoke Test
→ Artifact 보관
→ 테스트 환경 배포
→ E2E
→ 동일 Artifact를 Cloudflare 운영 환경에 배포
```

Cloudflare에서 소스코드를 다시 빌드하면 같은 Commit을 사용하더라도 빌드 환경이나 의존성 차이로 인해 E2E에서 검증한 결과물과 운영 결과물이 달라질 수 있다.

따라서 GitHub Actions에서 정적 Artifact를 한 번만 생성하고, 테스트 환경에서 E2E를 통과한 동일한 Artifact를 Cloudflare 운영 환경에 배포한다.

Frontend도 장애 발생 시 이전 버전으로 돌아갈 수 있도록 현재 운영 Artifact와 직전 2회 성공 배포 Artifact를 보존한다.

#### 3. 배포 버전 관리

Cloud Workflow는 실행이 시작되면 각 저장소에서 가장 최근에 정상적으로 생성되고 Smoke Test를 통과한 결과물을 가져오고, 해당 실행에서 사용할 버전을 고정한다.

```text
Frontend: Commit SHA · Artifact
Backend: Commit SHA · Image Digest
AI: Commit SHA · Image Digest
```

E2E 실행 중 새로운 결과물이 생성되더라도 이미 실행 중인 테스트의 대상은 변경하지 않는다. 새로운 결과물은 다음 Cloud Workflow에서 검증한다.

E2E에 성공하면 테스트에 사용한 동일한 결과물을 운영 환경에 배포하고, 다음 정보를 Workflow 실행 결과에 기록한다.

- Frontend Commit SHA와 Artifact
- Backend Commit SHA와 Image Digest
- AI Commit SHA와 Image Digest
- 배포 시간
- E2E 결과
- 운영 배포 결과

이를 통해 현재 운영에 배포된 Front, Back, AI 버전 조합을 확인할 수 있고 문제가 발생하면 이전에 배포에 성공한 Image와 Artifact를 사용하여 직전 정상 버전으로 롤백한다.

---

### 5. 실패 처리 정책

각 단계의 필수 검증에 실패하면 다음 단계로 진행하지 않는다.

| 실패 시점 | 처리 |
| --- | --- |
| PR Lint·Type/Static Check 실패 | `dev` 병합 차단 |
| Unit·Integration Test 실패 | `dev` 병합 차단 |
| App Build·Application Smoke Test 실패 | `dev` 병합 차단 |
| Docker Image Build 실패 | Container Smoke Test와 ECR Push 실행 안 함 |
| Container Smoke Test 실패 | ECR Push 및 Cloud 통합 Workflow 실행 안 함 |
| Image Scan 실패 | ECR Push 및 Cloud 통합 Workflow 실행 안 함 |
| Frontend Artifact Build 실패 | Preview Smoke Test와 Artifact 보관 실행 안 함 |
| Preview Smoke Test 실패 | Artifact 보관 및 Cloud 통합 Workflow 실행 안 함 |
| 테스트 환경 배포 실패 | E2E 및 운영 배포 실행 안 함 |
| E2E 실패 | 운영 배포 차단 및 기존 운영 버전 유지 |
| 운영 배포 실패 | 기존 운영 버전 유지 또는 직전 성공 버전으로 롤백 |
| 배포 후 Health Check 실패 | 신규 버전을 정상 배포로 기록하지 않고 직전 성공 버전으로 롤백 |

- 실패한 Workflow의 단계, 로그, Commit SHA를 기록하여 원인을 확인할 수 있도록 한다.
- 필수 테스트에 실패한 코드는 테스트를 제거하거나 건너뛰어 병합하지 않는다.
- 외부 서비스 장애와 애플리케이션 오류를 구분하여 기록한다.
- 실패한 E2E나 배포는 `workflow_dispatch`를 통해 같은 버전으로 다시 실행할 수 있다.
- 새로운 배포가 실패해도 현재 운영 중인 정상 버전은 유지한다.
- 롤백 시 이미 검증된 이전 Image와 Artifact를 사용하며 새로 빌드하지 않는다.