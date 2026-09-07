## CI 파이프라인 설계

### 0. 문제 정의

Frontend, Backend, AI가 각각 별도의 Repository에서 개발되며, 2주 정도의 MVP 개발 기간 동안 코드 변경과 통합이 반복된다.

테스트와 빌드를 매번 수동으로 실행하면 시간이 오래 걸리고, 담당자마다 검증 기준이 달라 일부 과정이 누락될 수 있다. 빌드되지 않거나 정상적으로 실행되지 않는 코드가 `dev` 브랜치에 합쳐지면 다른 팀원의 개발에도 영향을 줄 수 있다.

특히 우리 서비스는 매출 분석 결과와 운영 솔루션을 제공하므로, 기능 오류나 배포 실패로 인한 서비스 중단은 초기 사용자의 신뢰에 직접적인 영향을 준다. 따라서 코드가 통합되기 전에 정해진 기준으로 테스트하고, 배포에 사용할 수 있는 결과물인지 확인해야 한다.

다만 짧은 MVP 개발 기간과 팀의 테스트 코드 작성 범위를 고려해 모든 종류의 테스트를 CI에 포함하지는 않는다. 각 팀이 실제로 작성하고 유지할 수 있는 테스트와 빌드·실행 확인을 우선 자동화한다.

> PR에서는 핵심 테스트와 App Build를 통해 코드의 병합 가능 여부를 확인한다. dev 병합 후에는 Docker 이미지를 생성하고, 컨테이너 기동 확인에 성공한 이미지만 ECR에 저장한다.
CI의 완료 기준은 검사를 통과한 배포 후보의 생성·보관까지다. 

**현재 구조 및 CI 결과물**

- Frontend, Backend, AI, Cloud가 각각 별도의 Repository로 구성
- Frontend는 정적 Artifact 생성
- Backend와 AI는 Docker Image 생성
- Backend와 AI 이미지는 Amazon ECR에 저장
- Cloud Repository는 이후 CD와 운영 배포 Workflow 관리
- Backend, AI, MySQL, S3가 연동되어야 핵심 기능이 정상적으로 동작

**CI 흐름**

`Source Code → Test → Build → 결과물 실행 확인 → 배포 가능한 결과물 생성`

---

### 1. CI 도구


| 구분 | Jenkins | GitLab CI | GitHub Actions |
| --- | --- | --- | --- |
| 실행 환경 | 별도 Jenkins 서버 | GitLab Runner | GitHub Runner |
| 서버 구축 | 필요 | Runner 설치 필요 | 불필요 |
| 저장소 연동 | 별도 설정 필요 | GitLab과 연동 | GitHub와 바로 연동 |
| 초기 구축 부담 | 높음 | 중간 | 낮음 |

출처: [Jenkins vs GitLab CI/CD vs GitHub Actions](https://velog.io/@jiho920/DevOps-CICD-3대장-실행-구조-비교-Jenkins-vs-GitLab-CICD-vs-GitHub-Actions)

출처: [API 팀을 위한 CI 도구](https://apidog.com/kr/blog/best-continuous-integration-tools-api-teams/)

**결정: GitHub Actions를 사용한다.**

| 선택 근거 | 우리 서비스와의 연결 |
| --- | --- |
| GitHub 저장소·PR 연동 | 각 Repository의 PR에 검증 기준을 적용할 수 있다. |
| 기존 사용 경험 | 짧은 MVP 기간 안에 빠르게 구성하고 문제에 대응할 수 있다. |
| 별도 CI 서버 불필요 | 소규모 팀이 CI 서버를 추가로 구축하고 관리하지 않아도 된다. |

---

### 2. CI Trigger 정책

현재 각 Repository는 개발용 `feature` 브랜치와 개발 통합용 `dev` 브랜치를 사용한다.

#### 1. feature → dev PR

`dev` 브랜치를 대상으로 PR이 생성되거나, 해당 PR의 브랜치에 새로운 Commit이 추가되면 테스트와 App Build를 실행한다.

| Repository | 실행 내용 | 실패 시 처리 |
| --- | --- | --- |
| Frontend | Lint, 작성된 테스트, App Build | `dev` 병합 차단 |
| Backend | 작성된 테스트, App Build | `dev` 병합 차단 |
| AI | 작성된 테스트, App Build | `dev` 병합 차단 |

- `dev` 대상 PR에서만 실행한다.
- PR 브랜치에 새로운 Commit이 Push되면 최신 Commit을 다시 검증하고, 이때 이미 진행 중이던 이전 실행은 취소한다.
- PR이 없는 브랜치의 Push에는 실행하지 않아 중복 작업을 줄인다.
- 테스트 대상과 그 외의 결과에 대해서는 풀스택, AI 팀원들 모두 AI를 활용해서 결정하겠다고 한다.
- AI를 활용해 작성한 테스트도 각 팀원들이 입력값과 예상 결과를 검토한 뒤 CI에 포함한다.

#### 2. dev 병합 이후

PR 검증을 통과한 코드가 `dev`에 병합되면 배포에 사용할 결과물을 생성한다.

| Repository | 실행 내용 | 실패 시 처리 |
| --- | --- | --- |
| Frontend | 정적 Artifact 생성 → Build 결과 확인 → Artifact 보관 | Artifact 보관 중단 |
| Backend | Docker Image Build → 컨테이너 실행 확인 → ECR Push | ECR Push 중단 |
| AI | Docker Image Build → 컨테이너 실행 확인 → ECR Push | ECR Push 중단 |

일시적인 실행 환경 오류는 GitHub Actions의 Re-run 기능으로 같은 커밋을 다시 검사한다. 코드나 빌드 설정에 문제가 있다면 수정 커밋을 PR로 반영한 뒤 다시 검사한다.

PR 시간을 줄이기 위해 Docker 이미지 생성과 동작 확인은 dev 병합 후 수행한다. Docker 관련 오류가 병합 후 발견될 가능성은 남지만, 실패한 이미지는 ECR에 발행하지 않는다.

---

### 3. 테스트 범위

안정적인 결과물을 만들기 위해 테스트가 필요하지만, MVP 기간 안에 작성하고 유지할 수 있는 범위로 제한한다.

| 구분 | 확인 대상 | 실행 시점 |
| --- | --- | --- |
| 핵심 로직 테스트 | 개발팀이 작성한 테스트코드를 통한 핵심 로직의 정상 동작 확인 | `feature → dev` PR |
| App Build | 소스코드가 실행 가능한 결과물로 빌드되는지 확인 | `feature → dev` PR |
| AI Build | 논의 필요 | `push → dev` |
| 컨테이너 실행 확인 | Backend·AI 이미지로 컨테이너를 실행하고, 기본 Health Check에 응답하는지 확인 | `push → dev`, ECR Push 전 |


---

### 4. CI Pipeline
<img width="798" height="578" alt="image" src="https://github.com/user-attachments/assets/098a3ace-832e-49a8-bc0b-63d0d111ffae" />

> Docker Build와 실행 확인에 실패하면 ECR Push를 수행하지 않는다. ECR 저장과 Digest 기록까지 완료해야 결과물 발행 성공으로 처리한다.
---

### 5. CI 결과물 관리 전략

CI에서 생성한 결과물을 CD 단계에서 다시 빌드하지 않도록 한 번만 생성하고 버전을 식별할 수 있게 관리한다.

#### 1. Backend·AI Docker Image

Backend와 AI는 `dev` 병합 후 Docker Image를 생성한다. 컨테이너 실행 확인에 성공한 경우에만 Amazon ECR에 저장한다.

| 항목 | 정책 |
| --- | --- |
| Registry | Amazon ECR |
| Repository | Backend와 AI 각각 분리 |
| 생성 시점 | `dev` 병합 후 |
| ECR Push 시점 | 컨테이너 실행 확인 성공 후 |
| Image Tag | `<full-commit-sha>` |
| 결과물 식별 | Commit SHA와 Image Digest |
| `latest` | 배포 기준으로 사용하지 않음 |
| 태그 덮어쓰기 | 기존 Commit SHA 태그 덮어쓰기 금지(Tag Immutability 정책) |
| 재빌드 | CD 단계에서 다시 빌드하지 않음 |
| 보관 | 미사용 배포 후보 이미지는 2주 후 정리|
| 보존 대상 | 현재 운영 이미지와 직전 2회 성공 배포 이미지 |

- 실행 언어와 의존성 버전을 고정하고, 베이스 이미지 버전을 관리하며, 운영 EC2와 호환되는 CPU 아키텍처로 빌드한다. 
- 베이스 이미지나 의존성을 변경할 때는 변경 내용을 저장소에 반영해 다시 검증한다.
- Commit SHA는 어떤 소스코드로 이미지를 생성했는지 확인할 때 사용한다.
- Image Digest는 실제 이미지 내용을 식별하고, 같은 이미지를 사용했는지 확인할 때 사용한다.
- CD에는 소스 SHA와 ECR 이미지 주소·Digest를 전달한다.

`소스코드 추적: backend:<commit-sha>`

`실제 이미지 식별: backend@sha256:<image-digest>`

#### 2. Frontend 정적 Artifact

Frontend는 `dev` 병합 후 정적 Artifact를 한 번만 생성한다. Build 결과 확인에 성공한 경우에만 배포 가능한 결과물로 보관한다.

| 항목 | 정책 |
| --- | --- |
| 생성 시점 | `dev` 병합 후 |
| 식별 기준 | Commit SHA |
| 보관 시점 | Build 결과 확인 성공 후 |
| 보관 위치 | GitHub Actions Artifact |
| 재빌드 | CD 단계에서 다시 빌드하지 않음 |

Cloudflare에서 소스코드를 다시 빌드하지 않고, CI에서 생성한 동일 Artifact를 CD 단계에서 사용한다. Artifact 보관 기간과 Cloudflare 배포 방식은 CD 문서에서 정한다.

---

### 6. 실패 처리 정책

어느 단계에서든 실패하면 이후 작업을 실행하지 않는다.

- **테스트 실패**
  - App Build를 실행하지 않는다.
  - `dev` 병합을 차단한다.
  - 테스트나 코드를 수정한 뒤 다시 실행한다.

- **App Build 실패**
  - `dev` 병합을 차단한다.
  - 빌드 설정이나 코드를 수정한 뒤 다시 실행한다.

- **Docker Image Build 실패**
  - 컨테이너 실행 확인과 ECR Push를 실행하지 않는다.
  - Dockerfile이나 빌드 설정을 수정한 뒤 다시 실행한다.

- **컨테이너 실행 확인 실패**
  - 해당 이미지를 ECR에 올리지 않는다.
  - 애플리케이션이나 실행 설정을 수정한 뒤 다시 확인한다.

- **Frontend Build 결과 확인 실패**
  - 해당 Artifact를 배포 가능한 결과물로 보관하지 않는다.
  - 빌드 설정을 수정한 뒤 다시 확인한다.

- **ECR Push 또는 Digest 기록 실패**
  - 재실행할 때 같은 커밋의 이미지가 이미 저장돼 있으면 기존 Digest를 재사용한다.
  - 실패하거나 완료하지 못한 검사를 다시 수행한다.

#### 실패 확인

- GitHub Actions 실행 결과에 실패한 단계와 로그를 남긴다.
- PR 검증 실패는 PR 상태에 표시한다.
- 해당 Repository 담당자가 실패 원인을 확인하고 수정한다.

> 현재 팀이 실제로 작성한 테스트와 빌드·실행 확인을 모두 통과한 결과물만 배포 가능한 버전으로 생성한다.