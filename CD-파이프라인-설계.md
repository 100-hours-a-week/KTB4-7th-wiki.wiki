## CD 파이프라인 설계

### 0. 상황 정의

앞서 정한 CI 단계에 따르면 개발 후 PR을 통해서 프론트엔드 아티팩트 및 백엔드, AI 서버의 이미지가 만들어진다. 하지만, 새로운 이미지가 만들어졌다고 배포가 된 것은 아니다.
특히, 우리 팀의 상황 (빠른 개발 및 배포)에서는 매번 서버에 접속해서 직접 도커 컴포즈로 작업을 하는 것이 비효율적일 수 있다.

하지만 그렇다고 배포 과정을 완전히 자동화하기에는 테스트 과정이 완벽하지 않다. (MVP 단계에서 진행할 수 있는 테스트의 한계가 있음) → 테스트를 돌리고 만들어진 이미지임에도 문제가 있을 수 있다.

⇒ 그렇다면, 완전히 자동화하기보다는 실제 배포 전, 사람의 확인이 한번 들어가는 것으로 안정성을 높인다. 이때 모든 과정을 수동으로 확인하고 배포하기 보다, 어느정도 자동화된 워크플로우를 만들어두고, 이를 사람이 직접 실행하도록 하는 방향으로 한다.

또, 그럼에도 불구하고 가능한 중단을 허용하지 않는다.

### 1. CD 적용 방식

#### Continuous Delivery와 Continuous Deployment

| 구분 | Continuous Delivery | Continuous Deployment |
| --- | --- | --- |
| 배포 준비 | 자동화 | 자동화 |
| 운영 배포 시작 | 사람의 승인 또는 실행 | 자동 |
| 장점 | 운영 반영 전 확인 가능 | 빠른 배포 가능 |
| 단점 | 사람의 개입 필요 | 문제가 있는 버전도 자동 배포될 수 있음 |
| 현재 프로젝트 적합성 | **높음** | 낮음 |

#### 결정: Continuous Delivery

현재 서비스에서는 **Continuous Delivery 방식**을 사용한다.

CI에서 배포 가능한 결과물까지 자동으로 생성하지만, 결과물이 생성되었다고 바로 운영 환경에 배포하지는 않는다.

현재 MVP 단계에서는 테스트 범위에 한계가 있기 때문에 CI 검증을 통과한 결과물이라도 운영 배포 전에 한 번 확인할 필요가 있다고 판단했다.

따라서 Cloud Repository에 운영 배포 Workflow를 두고, 클라우드 담당자가 배포할 버전을 확인한 뒤 GitHub Actions의 `workflow_dispatch`로 직접 실행한다.

배포가 시작된 이후에는 다음 과정들은 자동으로 수행된다.

- 배포할 결과물 확인
- Docker Image Pull 및 컨테이너 실행
- Health Check
- 트래픽 전환
- 실패 시 기존 버전 유지 또는 롤백
- 배포 결과 기록

즉, 서버에 직접 접속해서 명령어를 실행하는 방식은 줄이고, **배포 시작 여부만 사람이 결정하고 실제 배포 과정은 자동화한다.**

---

### 2. CD Trigger 정책

운영 배포 Workflow는 Cloud Repository에서 관리한다.

#### Trigger

- workflow_dispatch

`push`나 `merge`를 운영 배포 Trigger로 사용하지 않는다.

CI에서 새로운 결과물이 생성되어도 바로 운영에 반영하지 않고, 담당자가 배포할 버전을 확인한 뒤 Workflow를 실행한다.

#### 배포 대상

Workflow 실행 시 사용할 결과물의 버전을 고정한다.

```text
Frontend
- Commit SHA
- Artifact ID

Backend
- Commit SHA
- ECR Image Digest

AI
- Commit SHA
- ECR Image Digest
```

#### 배포 기록

CD Workflow 실행 결과에는 다음 정보를 남겨둔다.

- Frontend Commit SHA / Artifact
- Backend Commit SHA / Image Digest
- AI Commit SHA / Image Digest
- 배포 시간
- Health Check 결과
- 배포 성공 여부
- 롤백 여부

이를 통해 현재 운영 중인 Frontend·Backend·AI 버전 조합을 확인하고, 문제가 발생했을 때 이전 정상 버전을 찾아서 롤백할 수 있도록 한다.

---

### 3. 배포 전략

#### 현재 환경

Backend와 AI는 각각 한 대의 EC2에서 Docker Compose로 실행한다.

단순히 docker compose down, docker compose up -d 로 기존 컨테이너를 종료한 뒤 새 버전을 실행하면,
새 컨테이너가 준비되는 동안 서비스가 중단될 수 있다.

또한 새 버전 실행에 실패하면 기존 버전을 다시 실행할 때까지 장애가 이어질 수 있다.

현재 서비스는 초기 사용자 규모가 작더라도 서비스 중단이 신뢰에 직접적인 영향을 줄 수 있기 때문에, **새 버전이 정상적으로 실행되는 것을 확인한 뒤 기존 버전과 교체하는 방식이 필요하다.** 

#### 배포 방식 비교

| 방식 | 특징 | 현재 환경에서의 판단 |
| --- | --- | --- |
| Recreate | 기존 버전을 종료한 뒤 새 버전 실행 | 배포 중 서비스 중단 발생 |
| Rolling Update | 여러 인스턴스를 순차적으로 교체 | 단일 EC2 환경에서는 적용 이점이 적음 |
| Canary | 일부 사용자만 새 버전으로 전달 | 현재 사용자 규모에 비해 구성이 복잡함 |
| Blue-Green | 기존 버전을 유지한 채 새 버전을 실행하고 확인 후 전환 | **현재 구조에 적합** |

#### => 결정: Blue-Green 방식

Backend와 AI는 기존 버전을 실행한 상태에서 새 버전을 별도의 컨테이너로 실행한다.

예를 들어 현재 Blue가 운영 중이라면 Green에 새로운 버전을 실행한다.

```text
Blue v1 운영 중
        ↓
Green v2 실행
        ↓
Health Check
        ↓
정상일 경우 트래픽 전환
        ↓
Green v2 운영
```

새 버전이 정상적으로 실행되지 않으면 트래픽을 전환하지 않고 기존 Blue 버전을 그대로 유지한다.

새 Green 버전의 Health Check가 성공하면 CD Workflow가 Nginx의 upstream을 Green 컨테이너로 변경하고 reload하여 트래픽을 자동으로 전환한다.

따라서 배포 중 문제가 발생하더라도 기존 정상 버전을 유지할 수 있고, 새 버전의 정상 동작을 확인한 뒤 트래픽을 전환하기 때문에 서비스 중단 시간을 줄일 수 있다.

이 때 Blue와 Green 컨테이너를 배포 시점에 함께 실행해야 하므로, EC2는 두 컨테이너를 동시에 실행할 수 있도록 충분한 CPU와 메모리 여유를 가져야 한다

### 4. CD Pipeline
```
CI 완료
│
├─ Frontend Artifact
├─ Backend ECR Image
└─ AI ECR Image
        │
        ▼
담당자가 배포 후보 확인
        │
        ▼
Cloud Repository
workflow_dispatch
        │
        ▼
배포 버전 고정
        │
        ├─ Frontend Artifact
        ├─ Backend Image Digest
        └─ AI Image Digest
        │
        ▼
신규 버전 배포
        │
        ▼
Health Check
        │
   ┌────┴────┐
 성공         실패
 │             │
 ▼             ▼
Nginx 트래픽   신규 버전 제거
자동 전환      │
 │             ▼
 ▼           기존 운영 버전 유지
신규 버전 운영
 │
 ▼
기존 버전 일정 시간 보존
 │
 ▼
배포 성공 기록
```