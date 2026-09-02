# EC2 + Docker Compose 기반 초기 배포 설계

## 인프라 설계를 위한 상황 정의 및 구성 결정

### 상황 정의

우리 서비스는 매출 데이터를 기반으로 개인 카페 점주에게 분석 결과와 운영 솔루션을 제공하는 초기 MVP 서비스이다.

초기 사용자 약 30명을 대상으로 실제 사용성을 검증하는 단계이므로, **비용 최소화보다 안정적인 서비스 제공과 데이터 보호를 통해 사용자 신뢰를 확보하는 것을 우선**한다.

다만 MVP 규모에서 필요 이상의 고가용성·확장 구조를 미리 도입하지는 않는다.

따라서 **안정성·복구 가능성·운영 가능성을 먼저 충족하고, 비슷한 수준의 선택지라면 비용이 더 낮은 방식을 선택**한다.


#### 인프라 선택 기준

1. **데이터 보호와 서비스 안정성**
2. **장애 영향 제한 및 복구 가능성**
3. **현재 팀이 운영 가능한 구조**
4. **빠른 개발·배포에 적합한 구조**
5. **위 조건이 비슷하다면 비용이 더 낮은 선택**

> **안정적인 서비스 제공을 통한 초기 사용자 신뢰 확보를 우선하고, 필요한 안정성을 충족한 범위 안에서 비용을 최적화한다.**




### 설계 문서 
- 해당 문서에는 정리본 및 결론 위주로 작성하였고, 더 상세한 비교 및 결정 과정 내용은 각각 문서에 따로 남겨두었습니다. 

| 구분 | 결정 | 상세 문서 |
| --- | --- | --- |
| 서비스 규모 및 요구사항 | 초기 사용자 30명 기준 | [[1. 상황정의 \|https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-1.-%EC%83%81%ED%99%A9%EC%A0%95%EC%9D%98]] |
| CSP | AWS | [CSP 비교 및 선택](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#csp-%EA%B2%B0%EC%A0%95) |
| Frontend | React CSR + Cloudflare Workers Static Assets | [Frontend 배포 방식 결정](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#1-%ED%94%84%EB%A1%A0%ED%8A%B8) |
| Backend / AI | EC2 서버 분리 | [Backend / AI 서버 구성](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#2-%EB%B0%B1%EC%97%94%EB%93%9C-%EC%84%9C%EB%B2%84%EC%99%80-ai-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC-%EA%B2%B0%EC%A0%95) |
| Database | RDS PostgreSQL 1개 인스턴스 | [Database 구성 결정](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#3-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B2%A0%EC%9D%B4%EC%8A%A4---rds-ec2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%AA%87-%EA%B0%9C) |
| 전체 아키텍처 | 인프라 구성 아키텍처 | [[3. 인프라 구성 아키텍처 \|https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-3.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98]] |



### 1. CSP — AWS

짧은 MVP 개발 기간과 소규모 운영 인력을 고려해, **팀이 가장 익숙하고 장애 대응 경험이 있는 AWS**를 사용한다.

**결정: AWS**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#csp-%EA%B2%B0%EC%A0%95)



### 2. Frontend — CSR + 관리형 정적 호스팅

로그인 후 개인 데이터를 조회하는 대시보드 중심 서비스라 SEO와 SSR의 필요성이 낮다. 별도 프론트 서버 운영을 피하고 배포·롤백 부담을 줄이기 위해 관리형 정적 호스팅을 사용한다.

**결정: React CSR + Cloudflare Workers Static Assets**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#1-%ED%94%84%EB%A1%A0%ED%8A%B8)



### 3. Backend / AI — 서버 분리

AI의 데이터 전처리와 외부 LLM 호출에서 발생하는 자원 사용 및 장애가 일반 API와 기존 결과 조회까지 영향을 주지 않도록 서버를 분리한다.

**결정: Backend EC2 / AI EC2 분리**

[→ 상세 비교 및 비용 산정](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#2-%EB%B0%B1%EC%97%94%EB%93%9C-%EC%84%9C%EB%B2%84%EC%99%80-ai-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC-%EA%B2%B0%EC%A0%95)



### 4. Database — RDS PostgreSQL

서비스 데이터와 LangGraph 체크포인트 모두 PostgreSQL을 사용한다. 초기 규모에서는 하나의 DB 인스턴스로 충분하므로 논리적으로 분리하고, 매출 데이터의 백업·복구 중요성을 고려해 관리형 DB를 사용한다.

**결정: RDS PostgreSQL 1개 인스턴스 + 논리적 분리**

[→ 상세 비교](https://github.com/100-hours-a-week/KTB4-7th-wiki/wiki/1%EB%8B%A8%EA%B3%84-%E2%80%90-2.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B2%B0%EC%A0%95#3-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B2%A0%EC%9D%B4%EC%8A%A4---rds-ec2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%AA%87-%EA%B0%9C)