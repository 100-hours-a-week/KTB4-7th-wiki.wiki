# 1단계: ERD 다이어그램 설계

## 1. 문서 정보

- ERD 원본: [ERDCloud](https://www.erdcloud.com/d/YCaxgrtSfbvMcQCHM)
- 설계 기준: 매장 단위의 매출 업로드, 분석, AI 솔루션, 알림 기능을 지원한다.
- 표기
  - `PK`: 기본키
  - `FK`: 외래키
  - `NULL`: 값 생략 가능
  - 식별자·참조키: `BIGINT UNSIGNED`
  - 금액: `BIGINT UNSIGNED`
  - 비율·좌표: `DECIMAL`

---

## 2. 도메인별 테이블 구성

| 도메인 | 테이블 |
| --- | --- |
| `AUTH` | `users`, `user_auth_providers`, `user_sessions`, `password_reset_tokens` |
| `STORE` | `stores`, `store_business_hours`, `store_holidays`, `menus`, `menu_images`, `menu_image_items` |
| `SALES` | `sales_uploads`, `sales_orders`, `sales_order_items`, `sales_daily_summaries`, `sales_hourly_summaries`, `sales_forecasts`, `analysis_runs`, `sales_analyses`, `analysis_metrics`, `menu_analysis_results` |
| `SOL` | `solution_bundles`, `solutions`, `saved_solutions`, `chat_messages` |
| `NOTI` | `notifications`, `notification_preferences` |
| `RANK` | `ranking_profiles`, `ranking_snapshots`, `ranking_entries` |
| 향후 확장 | `store_cost_items`, `reviews`, `review_analyses`, `weather_observations` |

---

## 3. 핵심 ERD

```mermaid
erDiagram
    USERS ||--|| STORES : owns
    USERS ||--o{ USER_SESSIONS : has
    USERS ||--o{ PASSWORD_RESET_TOKENS : requests
    USERS ||--o| NOTIFICATION_PREFERENCES : configures
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ SAVED_SOLUTIONS : saves
    USERS ||--o{ CHAT_MESSAGES : sends

    STORES ||--o{ STORE_BUSINESS_HOURS : has
    STORES ||--o{ STORE_HOLIDAYS : has
    STORES ||--o{ MENUS : manages
    STORES ||--o{ SALES_UPLOADS : uploads
    STORES ||--o{ SALES_ORDERS : records
    STORES ||--o{ SALES_DAILY_SUMMARIES : aggregates
    STORES ||--o{ SALES_HOURLY_SUMMARIES : aggregates
    STORES ||--o{ ANALYSIS_RUNS : analyzes
    STORES ||--o{ SOLUTION_BUNDLES : generates
    STORES ||--o| RANKING_PROFILES : has

    SALES_UPLOADS ||--o{ SALES_ORDERS : includes
    SALES_ORDERS ||--o{ SALES_ORDER_ITEMS : includes
    MENUS o|--o{ SALES_ORDER_ITEMS : matched_to

    ANALYSIS_RUNS ||--|| SALES_ANALYSES : produces
    SALES_ANALYSES ||--o{ ANALYSIS_METRICS : contains
    SALES_ANALYSES ||--o{ MENU_ANALYSIS_RESULTS : contains

    SALES_ANALYSES ||--o{ SOLUTION_BUNDLES : source
    SOLUTION_BUNDLES ||--o{ SOLUTIONS : contains
    SOLUTIONS ||--o{ SAVED_SOLUTIONS : saved_as
    SOLUTION_BUNDLES ||--o{ CHAT_MESSAGES : context

    RANKING_SNAPSHOTS ||--o{ RANKING_ENTRIES : contains
    RANKING_PROFILES ||--o{ RANKING_ENTRIES : ranked
```

---

## 4. 주요 엔터티 설계

### 4.1 사용자 및 인증

| 테이블 | 역할 | 주요 컬럼 및 제약 |
| --- | --- | --- |
| `users` | 사용자 계정 및 상태 관리 | `email` UNIQUE, `phone` UNIQUE, `password_hash`, `deleted_at` 논리 삭제 |
| `user_sessions` | 로그인 세션 관리 | `user_id` FK, `session_token_hash` UNIQUE, `expires_at`, `revoked_at` |
| `password_reset_tokens` | 비밀번호 재설정 링크 관리 | `user_id` FK, `token_hash`, `expires_at`, `used_at` |
| `user_auth_providers` | 외부 본인인증 연동 | V2 토스 본인인증용, `UNIQUE(provider, provider_subject)` |

- MVP는 이메일·비밀번호 및 세션 기반 인증을 사용한다.
- 비밀번호·세션 토큰·재설정 토큰은 원문이 아닌 해시값으로 저장한다.
- 회원 탈퇴는 `users.deleted_at`을 활용한 논리 삭제로 처리한다.

### 4.2 매장 및 메뉴

| 테이블 | 역할 | 주요 제약 |
| --- | --- | --- |
| `stores` | 매장 기본 정보 | `owner_user_id` UNIQUE, `business_registration_no` UNIQUE |
| `store_business_hours` | 요일별 영업시간 | `UNIQUE(store_id, day_of_week)` |
| `store_holidays` | 특정일 휴무 정보 | `UNIQUE(store_id, holiday_date)` |
| `menus` | 매장 메뉴 및 판매 상태 | `UNIQUE(store_id, name)` |
| `menu_images` | 메뉴판 이미지와 OCR 원본 | OCR 처리 상태 관리 |
| `menu_image_items` | OCR 인식 메뉴 후보 | 확정 시 `menus.id`와 연결 |

- MVP는 사용자 1명당 매장 1개를 지원한다.
- 다매장 확장 시 `stores.owner_user_id`의 UNIQUE를 제거하고 `store_members` 테이블을 추가한다.
- 메뉴 및 OCR 기능은 V2 확장 범위로 관리한다.

### 4.3 매출 업로드 및 주문 데이터

| 테이블 | 역할 | 주요 제약 |
| --- | --- | --- |
| `sales_uploads` | 월별 매출 파일 업로드 이력 | `UNIQUE(store_id, target_month)`, 파일 체크섬 중복 방지 |
| `sales_orders` | 업로드된 주문 데이터 | 업로드 단위 외부 주문번호 UNIQUE |
| `sales_order_items` | 주문별 메뉴·옵션 상세 | 주문과 메뉴 연결, 수량·금액 검증 |
| `sales_daily_summaries` | 일별 매출 집계 | `UNIQUE(store_id, sales_date)` |
| `sales_hourly_summaries` | 시간대별 매출 집계 | `UNIQUE(store_id, sales_date, hour_of_day)` |
| `sales_forecasts` | 매출 예측 결과 | 매장·예측일·모델 버전 단위 UNIQUE |

주문 금액 검증 규칙:

```text
순매출액 = 총매출액 - 할인금액 - 환불금액
주문항목 금액 = 수량 × 단가
```

### 4.4 분석 및 AI 솔루션

| 테이블 | 역할 |
| --- | --- |
| `analysis_runs` | 분석 실행 이력, 기간, 상태, 멱등성 키 관리 |
| `sales_analyses` | 분석 결과 요약 및 AI 인사이트 상태 |
| `analysis_metrics` | 매출액, 주문 수, 객단가 등 KPI 저장 |
| `menu_analysis_results` | 메뉴별 매출, 판매량, 순위 결과 |
| `solution_bundles` | 특정 일자의 매장별 솔루션 묶음 |
| `solutions` | AI가 생성한 개별 운영 솔루션 |
| `saved_solutions` | 사용자가 저장한 솔루션 |
| `chat_messages` | AI 챗봇 대화 및 솔루션 컨텍스트 |

- 분석 실행은 `idempotency_key`를 통해 중복 요청을 방지한다.
- 매장당 날짜별 솔루션 묶음은 하나만 생성한다.
- 솔루션은 분석 결과를 근거로 생성하며, 매장별로 조회한다.

### 4.5 알림

| 테이블 | 역할 | 주요 제약 |
| --- | --- | ---|
| `notifications` | 발송·읽음 상태를 포함한 알림 이력 | 사용자별 최신순 조회 인덱스 |
| `notification_preferences` | 알림 유형별 수신 설정 | 사용자당 1개 설정, `user_id` UNIQUE |

알림 설정 유형:

- 솔루션 제공 알림
- 매출 업로드 리마인드 알림
- 성장 랭킹 변동 알림 — V2 예정

### 4.6 성장 랭킹 — V2 예정

| 테이블 | 역할 |
| --- | --- |
| `ranking_profiles` | 매장별 익명 닉네임 관리 |
| `ranking_snapshots` | 집계 기간별 랭킹 결과 스냅샷 |
| `ranking_entries` | 스냅샷별 매장 순위·성장률·비교 매출 |

- 실제 매장명, 이메일, 사업자 정보, 실제 매출액은 랭킹에 노출하지 않는다.
- `ranking_profiles.anonymous_nickname`은 전체에서 UNIQUE해야 한다.
- 랭킹 결과는 기간별 스냅샷으로 보존하여 추적 가능하게 한다.

---

## 5. 주요 관계 및 무결성 규칙

| 관계 | 카디널리티 | 설명 |
| --- | --- | --- |
| `users` - `stores` | 1 : 1 | MVP 기준 사용자당 매장 1개 |
| `stores` - `sales_uploads` | 1 : N | 매장은 여러 월의 매출 파일을 업로드 가능 |
| `sales_uploads` - `sales_orders` | 1 : N | 하나의 업로드 파일은 여러 주문을 포함 |
| `sales_orders` - `sales_order_items` | 1 : N | 하나의 주문은 여러 주문 항목을 포함 |
| `analysis_runs` - `sales_analyses` | 1 : 1 | 분석 실행당 분석 결과 1개 |
| `sales_analyses` - `analysis_metrics` | 1 : N | 분석 결과에 여러 KPI 저장 |
| `solution_bundles` - `solutions` | 1 : N | 일별 솔루션 묶음에 여러 솔루션 포함 |
| `users` - `notifications` | 1 : N | 사용자별 다수의 알림 수신 |
| `ranking_snapshots` - `ranking_entries` | 1 : N | 랭킹 스냅샷에 다수의 순위 항목 포함 |

---

## 6. 향후 확장 테이블

| 테이블 | 도입 버전 | 목적 |
| --- | --- | --- |
| `user_auth_providers` | V2 | 토스 본인인증 연동 |
| `menus`, `menu_images`, `menu_image_items` | V2 | 메뉴 관리 및 메뉴판 OCR |
| `store_cost_items` | V2 | 임대료·인건비·원가율 기반 순수익 분석 |
| `weather_observations` | V2 | 날씨 기반 매출 분석 |
| `ranking_profiles`, `ranking_snapshots`, `ranking_entries` | V2 | 성장 랭킹 |
| `reviews`, `review_analyses` | V3 | 리뷰 수집 및 감정 분석 |

---

## 7. 참고 문서

- [ERD 정의서](https://www.notion.so/ERD-3d06c3b81f72801eacbec8ff1ba2fb6b?source=copy_link)
- [ERDCloud 다이어그램](https://www.erdcloud.com/d/YCaxgrtSfbvMcQCHM)