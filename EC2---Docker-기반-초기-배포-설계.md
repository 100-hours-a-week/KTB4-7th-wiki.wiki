## 인프라 설계를 위한 상황 정의 및 구성 결정

### 설계 문서 
- 해당 문서에는 핵심 결정과 근거를 요약하였고, 상세한 비교 및 결정 과정은 아래 문서에 별도로 정리하였습니다.

| 구분 | 결정 | 상세 문서 |
| --- | --- | --- |
| 서비스 규모 및 요구사항 | 초기 사용자 30명 기준 | [[1. 상황정의 \|https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-1.-%EC%83%81%ED%99%A9%EC%A0%95%EC%9D%98]] |
| 인프라 구성 요소 결정 | CSP, Frontend, Backend/AI, Database 등 구성 요소별 비교 및 선택  | [2. 인프라 구성 - 비교 및 결정](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95) |
| 전체 아키텍처 | 인프라 구성 아키텍처 | [[3. 인프라 구성 아키텍처 \|https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-3.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98]] |
| 도커 기반 구성 설계 | 도커 기반 설계 시 결정 사항들 | [[4. 도커 기반 구성 설계 \|]] |
| 현재 구조의 한계 정의 | 현재 구조에서 어떤 문제가 발생할 수 있는지 | [[5. 현재 구조의 한계 정의 \|https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-4.-%ED%98%84%EC%9E%AC-%EA%B5%AC%EC%A1%B0%EC%9D%98-%ED%95%9C%EA%B3%84-%EC%A0%95%EC%9D%98]] |



### 상황 정의

우리 서비스는 매출 데이터를 기반으로 개인 카페 점주에게 분석 결과와 운영 솔루션을 제공하는 초기 MVP 서비스이다.

초기 사용자 약 30명을 대상으로 실제 사용성을 검증하는 단계이므로, **비용 최소화보다 안정적인 서비스 제공과 데이터 보호를 통해 사용자 신뢰를 확보하는 것을 우선**한다.

다만 MVP 규모에서 필요 이상의 고가용성·확장 구조를 미리 도입하지는 않는다.

따라서 **안정성·복구 가능성·운영 가능성·신뢰도를 먼저 충족하고, 비슷한 수준의 선택지라면 비용이 더 낮은 방식을 선택**한다.


#### 인프라 선택 기준

1. **데이터 보호와 서비스 안정성**
2. **장애 영향 제한 및 복구 가능성**
3. **현재 팀이 운영 가능한 구조**
4. **빠른 개발·배포에 적합한 구조**
5. **위 조건이 비슷하다면 비용이 더 낮은 선택**

> **안정적인 서비스 제공을 통한 초기 사용자 신뢰 확보를 우선하고, 필요한 안정성을 충족한 범위 안에서 비용을 최적화한다.**




### 0. CSP — AWS

짧은 MVP 개발 기간과 소규모 운영 인력을 고려해, **팀이 가장 익숙하고 장애 대응 경험이 있는 AWS**를 사용한다.

**결정: AWS**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#0-csp-%EA%B2%B0%EC%A0%95)



### 1. Frontend — CSR + 관리형 정적 호스팅

로그인 후 개인 데이터를 조회하는 대시보드 중심 서비스라 SEO와 SSR의 필요성이 낮다. 별도 프론트 서버 운영을 피하고 배포·롤백 부담을 줄이기 위해 관리형 정적 호스팅을 사용한다.

**결정: React CSR + Cloudflare Workers Static Assets**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#1-%ED%94%84%EB%A1%A0%ED%8A%B8)



### 2. Backend / AI — 서버 분리

AI의 데이터 전처리와 외부 LLM 호출에서 발생하는 자원 사용 및 장애가 일반 API와 기존 결과 조회까지 영향을 주지 않도록 서버를 분리한다.

**결정: Backend EC2 / AI EC2 분리**

[→ 상세 비교 및 비용 산정](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#2-%EB%B0%B1%EC%97%94%EB%93%9C-%EC%84%9C%EB%B2%84%EC%99%80-ai-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC-%EA%B2%B0%EC%A0%95)



### 3. Database — RDS MySQL

초기 규모에서는 하나의 DB 인스턴스로 충분하므로 논리적으로 분리하고, 운영의 편리성을 고려해 관리형 DB를 사용한다.

**결정: RDS MySQL 1개 인스턴스 + 논리적 분리**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#3-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B2%A0%EC%9D%B4%EC%8A%A4---rds-ec2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%AA%87-%EA%B0%9C)

### 4. 원본 저장소 — Amazon S3

백엔드와 AI 서버가 공통으로 접근하고, 서버와 독립적으로 엑셀 원본을 보관하기 위해 객체 스토리지를 사용한다. 기존 AWS 인프라와의 연계 및 운영 부담을 고려해 S3를 선택한다.

**결정: 비공개 S3 버킷 + Presigned URL 업로드**


### 5. 네트워크 — 단일 VPC + 퍼블릭 EC2 + Nginx

별도 VPC로 분리할 요구가 없어 단일 VPC를 사용하고, 백엔드·AI 서버는 같은 퍼블릭 서브넷에 배치한다. 접근 통제를 전제로 인터넷 게이트웨이를 통해 외부와 통신하여 NAT 구성·비용을 줄인다. 현재 단일 백엔드 구조에서는 ALB 대신 백엔드 서버의 Nginx를 외부 진입점으로 사용한다.

**결정: 단일 VPC 내 백엔드, AI ec2 퍼블릭 서브넷 배치 + 백엔드 ec2 내 Nginx 를 사용 (ALB·NAT 미사용)**


### 6. 보안그룹 — 필요한 통신만 허용

백엔드 API의 외부 진입점은 Nginx의 HTTPS 443으로 제한하고, 실제 애플리케이션 포트는 공개하지 않는다. AI는 백엔드에서의 요청만, DB는 필요한 백엔드·AI 서버에서의 연결만 허용한다.

**결정: API 진입점만 외부 공개 + 서버별 보안그룹으로 내부 접근 제한**


### 인프라 아키텍처
<img width="1083" height="1008" alt="맴매_아키텍처-맴매 Architecture drawio" src="https://github.com/user-attachments/assets/593f4987-a3ea-4e04-9cd9-3a1264bb5834" />


