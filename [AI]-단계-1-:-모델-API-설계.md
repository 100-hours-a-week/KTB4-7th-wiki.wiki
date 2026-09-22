
# 1단계 — 모델 API 설계

* 기준 모델: **Ridge (alpha=12, 피처 7종)** — 예측모델 실험 최종 결론
* 기준 LLM: **Claude API** (MVP v1 고정)
* 기준 인프라: AI 서버 별도 EC2, Backend SG에서만 인바운드 허용


## 1. 설계 배경

맴매 AI는 **매출 예측**(마지막 데이터 다음 날부터 35일치 일별 메뉴 매출)과 **솔루션 생성**(오늘의 카드 3장 + 인사이트), **매출분석 인사이트 생성**(관찰형 발견 문장), **챗봇 답변**을 별도 책임으로 나눈다.

- 예측 모델(Ridge)과 카드 생성 모델(Claude API)은 계산 성격이 완전히 다르다 — 전자는 월 1회 배치, 후자는 매일 재실행 + 실시간 챗봇. 하나의 서버 프로세스에 묶으면 챗봇의 순간 부하가 예측 배치를 지연시킬 수 있다.
- Backend에 모델 호출 로직을 직접 넣으면 모델·프롬프트 교체가 Backend 배포에 종속된다. 실제로 예측 모델은 Ridge→(잠재적으로) TimesFM-3, LLM은 Claude API→로컬 vLLM(v2)로 바뀔 예정이므로 교체 비용을 계약으로 흡수해야 한다.
- 인프라 현황상 AI 서버는 Backend와 별도 EC2로 분리돼 있고 **Backend 보안그룹에서만 인바운드를 허용**한다(장애 격리 목적). 이 경계가 곧 이 문서가 다루는 API 경계다.

---

## 2. 서비스 요구사항

| 요구사항 | 설계 반영 |
|---|---|
| 업로드 시 35일 예측 | 예측은 배치 계산, 업로드 시 **1회만** 호출(`forecast/batch`). 마지막 데이터 다음 날부터 35일을 예측한다. 예측 종료일은 예측이 시작되는 달의 일수에 따라 달라지므로(31일 달 → 다음 달 4일, 30일 달 → 5일, 2월 → 3월 7일), Backend는 고정 일정이 아니라 **저장된 예측 종료일 기준**으로 업로드를 안내한다 — 시작 달 말일에 1회 안내하고, 다음 날부터 매일 08:00에 업로드 여부를 판단해 예측이 끊기기 전에 새 데이터를 받는다. 요청 시 재계산 없이 DB 조회만 |
| 매일 00:00 전일 실적 기반 솔루션 재생성 | `solutions/generate`를 업로드 직후(`UPLOAD`) + 매일 00:00(`SCHEDULED`) 재호출. 전일 00:00:00~23:59:59 실적 + 예측 모델 출력을 함께 전달. v2부터 날씨·공휴일 등 매일 바뀌는 외부 요인을 반영하기 위해 이 주기를 유지한다 |
| 신규/데이터 부족 매장 대응 | 이력 조건(3.3절)을 못 채우면 임의 추정 없이 `INSUFFICIENT_HISTORY`로 명시 반환하고, `solutions/generate`도 함께 생략한다(3.3절). 이 구간의 공백은 매출분석 인사이트가 메운다 |
| 매출분석 화면 AI 인사이트 | `sales-insights`로 관찰형 인사이트 생성(AN-01 ③ "AI가 발견했어요"). 실측 집계만 입력받아 forecast 이력과 무관하게 동작하며, 최소 표본(14일) 기준만 넘으면 신규 매장도 첫 업로드부터 이용 가능 |
| 실시간 챗봇 질의응답 | SSE 토큰 스트리밍(`chat/messages`), 세션 없이 사용자당 대화 이력 하나 |
| 모델·프롬프트 교체 시 Backend 영향 최소화 | Backend는 계산된 값만 소비, AI 내부 모델 교체는 이 계약 안에서 흡수(`modelVersion` 필드로만 드러남) |
| 장애 격리 | AI 서버 별도 EC2, Backend SG에서만 인바운드 허용 |
| LLM 비용 통제 | MVP는 Claude API 고정 트래픽(v1: 월 1천-5천 건 / v2(1년 후 성장 가정): 월 4-5만 건대), v2에 로컬 vLLM 배치 전환 검토 |

---

## 3. API 설계 원칙

### 3.1 책임 분리

- AI Server는 예측 계산과 카드/답변 생성만 담당하고, 서비스 DB(사용자·매장·저장 솔루션 등)를 직접 조회하지 않는다. Backend가 전달한 데이터만 사용한다.
- Backend는 사용자 인증, 매장 소유권 검증, 원본 매출 데이터·저장 정책(마이 솔루션 영구 보관, 00:00 미저장분 삭제)을 담당한다.
- AI Server가 반환하는 구조화된 `evidence`(근거 지표)는 Backend가 FE 노출용 문장으로 가공한다. 이 경계 덕분에 "이 숫자가 어디서 왔는가"가 항상 추적 가능하다.

### 3.2 통신 방식 분리

| 기능 | 통신 방식 | 선택 이유 |
|---|---|---|
| 매출 예측 배치 | 동기 HTTP | 업로드 시 1회만 호출, 결과를 즉시 DB(`sales_forecasts`)에 저장해야 함 |
| 솔루션 생성 | 동기 HTTP | 업로드 직후·매일 00:00 트리거되는 짧은 계산, 응답을 즉시 `solution_bundles`에 저장 |
| 매출분석 인사이트 생성 | 동기 HTTP | 업로드(데이터 갱신) 시점에만 트리거되는 짧은 계산, 응답을 즉시 저장 후 다음 업로드까지 재사용 |
| 챗봇 답변 | SSE 스트리밍 | 사용자가 기다리는 동안 토큰 단위로 즉시 보여줘야 함 |

### 3.3 데이터 계약과 최소 이력

- `forecast/batch`는 `dailySales`(누적 전체 일별 **메뉴 매출** 집계)로 매 업로드마다 재학습하고, **마지막 데이터 다음 날부터 35일**을 예측한다. 35일인 이유는 다음 업로드까지의 공백을 덮기 위해서다 — 월말까지의 데이터를 올리면 다음 달 전체와 그다음 달 4~7일까지 덮인다.
  - `amount`: 주차권·선불카드 충전 등 비메뉴를 제외한 메뉴 매출(`menu_net_amount`)
  - `orderCnt`: 메뉴 수량 합이 0보다 큰 유효 주문 수
  - `dailySales`는 날짜 오름차순이며 누락 없이 연속이어야 한다(매출이 없는 날은 `amount: 0`)
- **이력 조건** — 아래 두 가지를 모두 만족해야 예측한다.
  1. 예측 시작일이 속한 달의 **직전 두 달이 완전한 월**(1일~말일 데이터가 모두 존재)
  2. **학습 행 60행 이상**. 첫 데이터 월은 전월 피처(`prev_month_mean` 등)가 없어 학습 행에서 제외되므로, 실질적으로 "첫 달 + 완전한 2개월"이 필요하다
  - 이 조건은 기존 "3개월" 규칙을 `prev_growth`(전전월 대비 전월 증가율) 계산 요건에 맞춰 구체화한 것이다.
- **불완전한 월**(월 중간에 시작하거나 끝나는 달)도 학습과 피처 계산에 그대로 사용한다. 월 중간에 끝나는 파일도 이력 조건은 시작 달의 직전 두 달로 판정하므로 정상 예측된다 — 다만 전월 대비 비교와 업로드 주기를 위해 **말일까지 내보내기를 권장**한다.
- **피처 기준 고정** — 35일 전부 **예측 시작일이 속한 달의 직전 달** 집계로 `prev_month_mean`·`prev_month_dow_mean`·`prev_growth`를 채운다. 예측값을 다시 피처로 되먹이지 않는다(재귀 예측 금지).
  - 실측 검증(샘플 176일, 4개 시점): 다음 달로 넘어가는 구간에서 이 방식이 MAPE 12.11%로, 그 달 예측 평균을 전월 값으로 이어 붙이는 방식(19.04%)보다 낮았다. 최근 30일 이동 평균으로 기준을 바꾸는 안도 비교했으나 4개 시점 통합 13.26%로 현행(12.63%)보다 나빠 채택하지 않았다.
- 이력이 부족하면 임의 추정값을 만들지 않고 `INSUFFICIENT_HISTORY` 상태로 명시 반환한다. Backend는 이 상태를 받으면 `solutions/generate` 호출과 챗봇 사용을 모두 차단한다(7.2·7.3절 참고) — 솔루션 카드는 관찰에 더해 **행동을 처방**하므로, 표본이 얇은 구간에서 잘못된 처방을 내보내는 위험이 순수 관찰보다 크다.
- 이 구간의 사용자 공백은 `sales-insights`(7.3절)가 메운다. 이 API는 forecast 이력과 무관하게, 실측 집계만으로 동작하는 **자체 최소 기준(14일)**을 따로 둔다 — 두 기준이 다른 이유는 "모델 학습 요구사항"(forecast)과 "패턴 판단에 필요한 최소 표본"(insights)이 서로 다른 문제이기 때문이다.

---

## 4. 전체 API 구성

| 엔드포인트 | 메서드 | 기능 | 버전 |
|---|---|---|---|
| `/internal/v1/ai/forecast/batch` | POST | 마지막 데이터 다음 날부터 35일 일별 매출 예측 일괄 생성 (업로드 시 1회, 이력 조건 충족 매장만) | v1 |
| `/internal/v1/ai/solutions/generate` | POST | 오늘의 솔루션 카드 최대 3장 생성 (업로드 직후 + 매일 00:00, 이력 조건 충족 매장만) | v1 |
| `/internal/v1/ai/sales-insights` | POST | 매출분석 화면용 관찰형 인사이트 최대 3건 생성 (업로드 시점마다, 누적 실측 14일 이상) | v1 |
| `/internal/v1/ai/chat/messages` | POST | 챗봇 질문 답변 생성 (SSE 스트리밍) | v1 |
| `/internal/v1/ai/menu-recognition` | POST | 메뉴판 사진에서 이름·가격 인식 | v2 |
| `/internal/v1/ai/reviews/summarize` | POST | 리뷰 감성 요약 배치 생성 | v3 |

### AI → BE API (챗봇 에이전트 툴)

챗봇이 답변 중 필요한 지표를 직접 조회하는 툴. **v1 MVP는 4종만 활성화**한다 — 순이익·리뷰는 원본 데이터를 만드는 BE 잡이 아직 없어 호출해도 항상 빈 값이라 v2·v3로 미룬다. BE 분석 모듈의 사전 집계 테이블을 조회하며, 매출분석 화면과 계산 로직을 공유한다.

| 엔드포인트 | 메서드 | 기능 | 버전 |
|---|---|---|---|
| `/internal/v1/sales/summary` | GET | 기간 매출 요약·전기 대비 증감 | v1 |
| `/internal/v1/sales/categories` | GET | 카테고리·상품별 기여도 | v1 |
| `/internal/v1/sales/hourly-profiles` | GET | 요일 × 시간 매출 분포 | v1 |
| `/internal/v1/sales/forecasts` | GET | 저장된 일별 예측 조회 | v1 |
| `/internal/v1/profit` | GET | 고정비 반영 순이익 | v2 |
| `/internal/v1/reviews/summary` | GET | 저장된 리뷰 감성 요약 | v3 |

---

## 5. 서비스 연동 구조

```mermaid
sequenceDiagram
    participant FE as 프론트엔드
    participant BE as 백엔드(BE)
    participant AI as AI 서버
    participant DB as DB

    FE->>BE: 매출 업로드(UP-01)
    BE->>AI: POST /internal/v1/ai/forecast/batch (dailySales, forecastStartDate)
    AI-->>BE: 200 OK (predictions 35건) 또는 INSUFFICIENT_HISTORY
    BE->>DB: sales_forecasts 저장

    alt 이력 조건 충족
        BE->>AI: POST /internal/v1/ai/solutions/generate (triggerType=UPLOAD)
        AI-->>BE: 200 OK (solutionCards, modelVersion)
        BE->>DB: solution_bundles 저장
        Note over BE,AI: 매일 00:00 — 전일 실적 조회 후 solutions/generate 재호출(SCHEDULED)
    else 이력 부족 (INSUFFICIENT_HISTORY)
        Note over BE,AI: solutions/generate 생략 · 챗봇 차단
    end

    opt 누적 실측 14일 이상
        BE->>AI: POST /internal/v1/ai/sales-insights (실측 집계만)
        AI-->>BE: 200 OK (insights)
        BE->>DB: 인사이트 저장
        Note over BE,AI: 다음 업로드 전까지 재사용 — 매일 재호출하지 않음
    end

    FE->>BE: GET /solutions/today (화면용 별도 API)
    BE-->>FE: solutionCards를 문장형 evidence로 가공해 반환

    Note over FE,AI: 챗봇 질의응답
    FE->>BE: 챗봇 질문 전송
    BE->>AI: POST /internal/v1/ai/chat/messages (question, context)

    opt 컨텍스트만으로 답변 불가
        AI->>BE: GET /internal/v1/sales/... (툴 4종(v1 MVP) 중 필요한 것 호출)
        BE-->>AI: 지표 반환
    end

    AI-->>BE: SSE 토큰 스트리밍
    BE-->>FE: SSE 중계
```

1. Client가 매출을 업로드하면 Backend가 사용자 인증과 매장 소유권을 검증한 뒤 AI Server에 내부 API를 호출한다.
2. 예측은 업로드 시 1회만 호출되고, 결과가 DB에 저장된 뒤로는 조회만 이뤄진다.
3. 솔루션 생성은 이력 조건(3.3절)을 충족한 매장에 한해 업로드 직후 1회 + 매일 00:00 재호출된다. 이때 Backend는 전일(작일) 00:00:00~23:59:59 매출 실적을 조회해 예측 모델 출력과 함께 전달한다. 이력 조건을 못 채우면 이 호출 자체를 생략하고 챗봇도 차단한다.
4. 매출분석 인사이트는 예측 이력과 무관하게, 누적 실측이 14일 이상이면 업로드 시점마다 생성된다. 매일 재호출하지 않고 다음 업로드 전까지 그대로 재사용한다.
5. AI Server가 생성한 예측·솔루션·인사이트 결과를 Backend가 저장한 뒤 FE 전용 API로 가공해 제공한다.
6. Client의 챗봇 질의는 Backend를 거쳐 AI Server(`chat/messages`)로 전달된다. AI Server는 전달받은 컨텍스트만으로 답변이 부족하면 Backend의 조회 툴 4종(v1 MVP)을 직접 호출해 지표를 확인한다.
7. AI Server가 생성한 답변은 토큰 단위로 스트리밍되며, Backend는 이를 그대로 Client에 중계한다.

---

## 6. 공통 계약

### 6.1 연결 정보

| 항목 | 내용 |
|---|---|
| 배치 위치 | 별도 EC2 (Backend와 분리, 장애 격리 목적) |
| 인바운드 허용 | Backend 보안그룹에서만 허용 — AI 서버는 외부에 노출되지 않음 |
| Content-Type | `application/json` (SSE 응답만 `text/event-stream`) |
| 앱 레벨 인증 | **없음** — 양방향 모두. 인바운드를 보안그룹으로만 제한하며(2026-09-16 팀 확정), AI → Backend 툴 호출도 별도 `X-Internal-Api-Key` 없이 같은 네트워크 경계로 제어한다 |
| 성공 상태 | `200` |
| 실패 상태 | `422`, `500`, `502`, `504` (챗봇 데이터 부족만 `403`, ⚠️ 다른 엔드포인트처럼 `200`+`INSUFFICIENT_DATA`로 통일하는 방향이 논의 중이나 아직 미확정·미구현) |

### 6.2 인증 및 인가

BE ↔ AI 호출은 내부 서비스 간 통신으로 한정하며, **경계는 보안그룹이다.** 별도의 앱 레벨 API 키 인증은 양방향 모두 두지 않는다(2026-09-16 팀 확정, 인프라 네트워크 경계로 대체).

- AI 서버는 앱 레벨 인증을 두지 않는다. 인바운드를 Backend 인스턴스에서만 허용하므로 애플리케이션이 한 번 더 검증할 실익이 없다.
- Backend가 사용자 인증과 매장 접근 권한을 먼저 검증한다.
- AI Server는 사용자 로그인 토큰을 받지도, 해석하지도 않는다.
- 사용자 권한 정책은 Backend에 집중해 두 서비스에서 권한 로직이 중복·불일치하는 것을 방지한다.
- 반대 방향(AI → Backend 조회 툴)도 마찬가지로 앱 레벨 키 검증 없이, 같은 네트워크 경계 안에서만 호출 가능하다.

### 6.3 공통 성공 응답 형식

성공 데이터는 전부 `data` 안에 넣고, 최상위에는 `message` 와 업무 상태(`status`)만 둔다.

```json
{ "message": "안내 문구", "data": { } }
```

`status` 는 **업무 상태 구분이 필요한 응답에만** 붙인다(`COMPLETED`·`INSUFFICIENT_DATA`·`EMPTY`·`FAILED` 등). 정상 처리만 있는 응답에는 넣지 않는다 — 예측 성공 응답에 `status` 가 없는 이유다.

### 6.4 공통 오류 응답 형식

```json
{ "message": "사용자에게 보여줄 한글 안내 문구", "data": null }
```

클라이언트가 분기해야 하면 `failReason` 같은 부가 필드를 함께 내린다.

```json
{ "message": "예측에 필요한 매출 이력이 부족합니다.", "failReason": "INSUFFICIENT_HISTORY", "data": null }
```

| HTTP 상태 | 의미 |
|---|---|
| `403` | 데이터 부족으로 챗봇 이용 불가(7.4절) (⚠️ `200`+`INSUFFICIENT_DATA` 통일 방향 논의 중 — 미확정) |
| `422` | 필수 필드 누락 / 값 형식 오류 / 도메인 검증 실패 |
| `500` | AI 서버 내부 오류 |
| `502` | 모델 공급자(Claude API 등) 호출 실패 |
| `504` | 처리 시간 초과 |

별도의 숫자·영문 `errorCode` 체계와 `traceId` 는 두지 않는다. HTTP 상태 + `message` 조합으로 충분하다고 판단했다.

### 6.5 필드 규칙

- 모든 JSON 필드는 `camelCase`를 쓴다.
- 숫자 ID(`storeId`, `uploadId`, `salesAnalysisId` 등)는 안전한 양의 정수를 쓴다.
- **정의되지 않은 요청 필드는 무시한다.** Backend 와 AI 가 따로 배포되므로, 한쪽이 필드를 먼저 추가해도 다른 쪽이 `422` 로 막지 않아야 배포 순서에 묶이지 않는다.
- **금액·개수는 정수, 비율·증감률은 소수다.** 62% 는 `0.62` 로 주고받는다. 금액을 실수로 두면 Backend 가 일별 값을 월 합계로 집계할 때 오차가 쌓이므로 원 단위 정수를 유지한다.

---

## 7. 상세 API 명세

### 7.1 매출 예측 배치 — `POST /internal/v1/ai/forecast/batch`

#### 모델 근거

| 항목 | 내용 |
|---|---|
| 채택 모델 | **Ridge (alpha=5)** — `OneHotEncoder(dow)` + `StandardScaler` + `Ridge` |
| 예측 방식 | **35일 direct 예측** — lag 피처 배제(재귀형 예측의 오차 누적을 원천 차단). 35일 전부 예측 시작 달의 직전 달 집계로 피처를 고정한다(3.3절) |
| 피처 (7종, 전부 예측 시점에 이미 확정된 값만 사용) | `dow`, `is_offday`(주말 ∪ 공휴일), `is_holiday_weekday`(주말과 겹치지 않는 공휴일), `day_of_month`, `prev_month_mean`, `prev_month_dow_mean`, `prev_growth` — 주말·공휴일을 각각 플래그로 두면 겹치는 날이 이중 계상된다(단계2 §5.11) |
| 예측 대상 | 일별 **메뉴 매출**(비메뉴 제외) 35일치. **시간대·메뉴별 예측 없음** |
| 학습 데이터 | 누적 전체 `dailySales`. 업로드마다 재학습한다 |
| 이력 조건 | 시작 달의 직전 두 달 완전 + 학습 행 60행 이상(첫 데이터 월 제외) — 3.3절 |
| 예측구간 | **80% 예측구간**을 함께 반환. 매장 자신의 데이터로 내부 백테스트를 돌려 상대오차 분위수를 구하고 예측값에 곱한다 |
| 추론 비용 | 학습·추론은 수십 ms. 예측구간 산출용 내부 백테스트가 더해져 응답 전체는 1초 남짓이다(업로드 시 1회 호출) |
| 서비스 흐름 | 업로드 시 재학습 → 35일 예측을 DB에 저장 / 조회 요청 시엔 재계산 없이 DB 조회만 |

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `storeId` | int | O | 매장 ID |
| `uploadId` | int | O | 이번 업로드 건 ID |
| `analysisRunId` | int | O | Backend 분석 실행 ID(`analysis_runs.id`). AI 는 예측에 쓰지 않고 추적용으로만 받는다 |
| `forecastStartDate` | string (`YYYY-MM-DD`) | O | 예측 시작일. `dailySales`의 마지막 날짜 + 1일이어야 한다(다르면 `422`) |
| `dailySales` | array | O | 누적 전체 일별 메뉴 매출 집계. 날짜 오름차순·연속(3.3절) |
| `dailySales[].date` | string (`YYYY-MM-DD`) | O | 매출 발생일 (자정 기준 `calendar_date` — POS 화면과 대조 가능하도록 통일) |
| `dailySales[].amount` | int (원) | O | 해당일 메뉴 매출(`menu_net_amount`) |
| `dailySales[].orderCnt` | int | O | 해당일 유효 주문 수. 현재 모델 피처로는 미사용 — 추후 피처 확장 대비 스키마에 유지 |

```json
{
  "storeId": 1024,
  "uploadId": 583,
  "analysisRunId": 902,
  "forecastStartDate": "2026-09-01",
  "dailySales": [
    { "date": "2025-12-08", "amount": 887700, "orderCnt": 69 },
    { "date": "2026-08-30", "amount": 1503200, "orderCnt": 118 },
    { "date": "2026-08-31", "amount": 1412000, "orderCnt": 104 }
  ]
}
```

#### 📤 응답 (200, 이력 충분)

| 필드 | 타입 | 산출 방식 | 설명 |
|---|---|---|---|
| `message` | string | 고정 | 안내 문구 |
| `data.forecastStartDate` | string | 요청값 그대로 | 예측 시작일 |
| `data.forecastEndDate` | string | 시작일 + 34일 | 예측 종료일 |
| `data.horizonDays` | int | 고정 | `35` |
| `data.predictions[]` | array | Ridge 모델 추론 결과 | **35건** |
| `data.predictions[].targetDate` | string | — | 예측 대상일 |
| `data.predictions[].predictedSalesAmount` | int (원) | Ridge 추론값을 반올림 | 해당일 예측 메뉴 매출. **정수** — ERD `sales_forecasts.predicted_sales_amount` 가 `BIGINT UNSIGNED` 다 |
| `data.predictions[].lowerBound` | int (원) | 잔차 10% 분위수 | 80% 예측구간의 하한 |
| `data.predictions[].upperBound` | int (원) | 잔차 90% 분위수 | 80% 예측구간의 상한 |
| `data.predictions[].modelVersion` | string | — | `ridge-2026-09-16`. 항목별로 내린다(ERD 가 행 단위로 저장) |

세 금액 모두 원 단위 정수이며 `lowerBound` ≤ `predictedSalesAmount` ≤ `upperBound` 를 만족한다
(ERD 에 같은 조건의 CHECK 제약이 있다).

정상 응답에는 `status` 를 넣지 않는다(6.3절). `basisDate`·`storeId`·`generatedAt` 도 내리지 않는다 — Backend 가 저장할 때 채우는 값이다.

```json
{
  "message": "예측을 생성했습니다.",
  "data": {
    "forecastStartDate": "2026-09-01",
    "forecastEndDate": "2026-10-05",
    "horizonDays": 35,
    "predictions": [
      { "targetDate": "2026-09-01", "predictedSalesAmount": 1180000,
        "lowerBound": 977000, "upperBound": 1480000, "modelVersion": "ridge-2026-09-16" },
      { "targetDate": "2026-10-05", "predictedSalesAmount": 1240000,
        "lowerBound": 1027000, "upperBound": 1555000, "modelVersion": "ridge-2026-09-16" }
    ]
  }
}
```

**공휴일 여부(`isHoliday`)는 내리지 않는다.** Release 1 범위가 아니다 — 모델은 내부적으로 `is_offday`·`is_holiday_weekday` 로 쓰지만 응답에 노출하지 않는다.

**월 합계·요일 평균은 AI가 계산하지 않는다.** 저장된 일별 예측을 Backend 분석 모듈이 집계한다.
- 35일 예측은 두 달에 걸치고, 다음 업로드 때 겹치는 4~7일이 새 예측으로 교체된다. AI가 한 번 계산해 넘긴 합계는 그 시점에 낡으므로, **저장된 일별 값에서 매번 다시 집계해야 화면과 DB가 일치**한다.
- 전월 대비 증감률에 필요한 전월 실측 합계도 Backend의 일별 집계 테이블에 있다.
- 3단계 모듈 책임(집계는 BE 분석 모듈, AI는 계산 결과만 반환)과도 맞는다.

#### 예측구간

Ridge 는 점추정만 내므로 구간이 따라오지 않는다. 대신 매장 자신의 데이터로 **내부 백테스트**를
돌려 상대오차 분포를 구하고, 그 분위수를 예측값에 곱한다.

**예측 기간별로 나누지 않는다.** 267일 실측에서 구간폭이 1\~7일 41%, 8\~21일 43%, 22\~35일 42%로
거의 같았다. 피처가 시작 달의 직전 달 집계로 고정된 direct 예측이라, 예측 기간이 길어져도 오차가
누적되지 않기 때문이다.

**커버리지 실측** (267일, 원점 183개, 예측-실측 5,810건)

| 목표 | 실측 커버리지 | 구간폭 |
|---|---|---|
| 80% | **80.0%** (구간별 78.7 / 79.3 / 81.5%) | 예측값의 42% |
| 90% | 90.3% | 55% |

구간을 만드는 분위수도 **그 원점 이전 잔차로만** 뽑아 운영과 같은 조건으로 측정했다. 같은 잔차로
구간을 만들고 같은 잔차로 커버리지를 재면 정의상 목표치가 나와 의미가 없다. 90% 도 잘 맞았으나
구간폭이 55% 라 화면에 쓰기 어려워 **80% 를 채택**했다.

구간은 **비대칭**이다(하단 −17%, 상단 +25%). 매출은 아래로 빠지는 폭보다 위로 튀는 폭이 커서
`±x%` 로 표현할 수 없고, 상·하한을 따로 저장해야 한다.

게이트를 막 통과한 신규 매장은 백테스트 원점이 몇 개 안 돼 잔차가 60건에 못 미친다. 이때는
측정해 둔 기본 분위수를 쓴다 — 표본이 한 매장뿐이라 잠정치이며, 매장이 늘면 다시 잡아야 한다.

#### 예측 기간 겹침 처리

업로드마다 35일이 새로 내려가므로 직전 예측과 최대 7일이 겹친다(예: 8/31까지 업로드 → 9/1\~10/5, 9/30까지 업로드 → 10/1\~11/4). **같은 날짜는 최신 업로드의 예측으로 교체**한다.

또 예측 시작일은 업로드 날짜가 아니라 데이터 마지막 날 + 1일이므로, 늦게 업로드하면 이미 지난 날짜의 예측이 함께 내려간다(10/3에 9월 데이터 업로드 → 10/1\~10/2 포함). **저장은 그대로 하고 화면·솔루션에서는 오늘 이후 날짜만 사용**한다.

#### 이력 부족 시 (200, `INSUFFICIENT_HISTORY`)

| 조건 | 동작 |
|---|---|
| 시작 달의 직전 두 달 완전 + 학습 행 60행 이상 | 정상 예측 |
| 둘 중 하나라도 미충족 | 예측 불가. `200` + `status: "INSUFFICIENT_DATA"` |

요청 자체는 정상이므로 `422` 가 아니라 **업무 상태로 구분**한다(6.3절). 사유는 `data.missingData` 배열에 담는다.

```json
{
  "message": "예측에 필요한 매출 이력이 부족합니다.",
  "status": "INSUFFICIENT_DATA",
  "data": {
    "missingData": ["INSUFFICIENT_HISTORY"],
    "incompleteMonths": [],
    "requiredTrainingRows": 60,
    "providedTrainingRows": 59
  }
}
```

`incompleteMonths`·`requiredTrainingRows`·`providedTrainingRows` 는 확장 필드다. 완전월 2개와 학습 60행은 **AND 조건**이라, `missingData` 만으로는 어느 쪽에 걸렸는지 Backend 가 알 수 없다.

첫 업로드에 이력이 모자라면 이 경로를 탄다(과거 데이터를 충분히 한 번에 올리면 첫 업로드부터 정상 예측이 가능하다). Backend는 이 응답을 받으면 `solutions/generate` 호출과 챗봇 사용을 차단하고(3.3절), 매출분석 화면용 `sales-insights`(7.3절)만 호출한다.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 재시도 | 최종 실패 처리 |
|---|---|---|---|
| `422` | 필수 데이터 누락 / 형식 오류 / `forecastStartDate`가 `dailySales` 마지막 날짜 + 1일이 아님 / `dailySales` 날짜 누락·중복·역순 | 재시도 안 함(재시도해도 동일하게 실패) | 즉시 실패 처리 → Backend가 재업로드 유도 |
| `500` | 예측 처리 중 오류 | 1~2회 재시도 | 재시도 소진 시 "서버 처리 실패"로 Backend에 반환 |
| `504` | 예측 처리 시간 초과 | 1~2회 재시도 | 재시도 소진 시 "분석 엔진 오류"로 Backend에 반환 |

---

### 7.2 솔루션 생성 — `POST /internal/v1/ai/solutions/generate`

원본 거래 데이터가 아니라 Backend가 미리 계산한 지표만 전달한다(환각 방지, 입력 토큰 절감). v1의 생성 모델은 **Claude API**(`claude-sonnet-4-5` — 실측 검증한 버전)를 쓴다. v2에서 로컬 vLLM(qwen3-14b 등)으로 전환을 검토 중이나 이 계약 자체는 바뀌지 않는다.

**이력 조건(3.3절)을 충족하지 못한 매장은 이 API를 호출하지 않는다.** 매출분석 화면용 관찰형 인사이트는 `sales-insights`(7.3절)가 별도로 제공한다.

**트리거별 데이터 기준**

| triggerType | 호출 시점 | 데이터 기준 |
|---|---|---|
| `UPLOAD` | 매출 업로드 직후 1회 | 방금 업로드된 최신 데이터 기준 |
| `SCHEDULED` | 매일 00:00 | **전일(작일) 00:00:00~23:59:59** 매출 실적 + 저장된 예측 모델 출력(`SALES_PREDICTION`)을 결합. v2부터 날씨·공휴일 등 매일 바뀌는 외부 요인도 이 시점에 함께 반영한다 |

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `storeId` | int | O | 매장 ID |
| `salesAnalysisId` | int | O | Backend가 이번 분석을 저장한 `sales_analyses.id` — 추적용 참조키 |
| `targetDate` | string (`YYYY-MM-DD`) | O | 솔루션 생성 대상 날짜 |
| `triggerType` | string | O | `UPLOAD` / `SCHEDULED` |
| `metrics` | object | O | Backend 분석 모듈이 계산한 지표 묶음 |
| `metrics.salesSummary` | object | O | 기준일 하루 매출 요약 |
| `metrics.salesSummary.netSales` | int | O | 해당일 순매출(원) |
| `metrics.salesSummary.vsPrevPeriod` | float | O | 전일 대비 증감율(소수, 6.5절) |
| `metrics.predictedSalesToday` | int | X | `targetDate` 예측 매출(원). `targetDate`가 저장된 예측 구간을 벗어난 경우(예: 새 업로드 전 월 경계) 이 필드가 없음. 이력 조건을 충족하지 못한 매장은 애초에 이 API를 호출하지 않으므로 이 사유로는 발생하지 않는다(3.3절) |
| `metrics.hourlyProfile[]` | array | O | 시간대별 매출 분포 |
| `metrics.hourlyProfile[].dayType` | string | O | `WEEKDAY` / `WEEKEND` — 이 매장은 주말과 평일의 시간대 패턴이 크게 달라(주말 특정 시간대가 평일 대비 수 배) 구분 없이 평균하면 카드 근거가 틀어짐 |
| `metrics.hourlyProfile[].hour` | int | O | 0~23 |
| `metrics.hourlyProfile[].amount` | int | O | 해당 `dayType`·시간대 평균 매출(원) |
| `metrics.categoryBreakdown[]` | array | O | 카테고리별 매출 비중 |
| `metrics.categoryBreakdown[].name` | string | O | 카테고리명 |
| `metrics.categoryBreakdown[].share` | float | O | 매출 비중(0~1) |
| `metrics.categoryBreakdown[].vsPrevPeriod` | float | O | 그 카테고리 매출액 자체의 전기 대비 증감율(비중 변화가 아님) |
| `metrics.reviewSummary` | object 또는 `null` | X | 리뷰 요약(v3 연동 전까지 `null`) |

```json
{
  "storeId": 1024,
  "salesAnalysisId": 771,
  "targetDate": "2026-08-31",
  "triggerType": "SCHEDULED",
  "metrics": {
    "salesSummary": { "netSales": 1183600, "vsPrevPeriod": -0.12 },
    "predictedSalesToday": 1250000,
    "hourlyProfile": [
      { "dayType": "WEEKDAY", "hour": 14, "amount": 30000 },
      { "dayType": "WEEKEND", "hour": 14, "amount": 92000 }
    ],
    "categoryBreakdown": [
      { "name": "커피", "share": 0.62, "vsPrevPeriod": -0.12 }
    ],
    "reviewSummary": null
  }
}
```

#### 📤 응답 (200)

| 필드 | 타입 | 설명 |
|---|---|---|
| `message` | string | 안내 문구 |
| `data.solutionCards[]` | array | **최대 3개**(제품 정책 확정 사항) |
| `data.solutionCards[].rankNo` | int | 표시 순서 1~3 (ERD `solutions.rank_no`) |
| `data.solutionCards[].title` | string | 카드 제목(한 줄) |
| `data.solutionCards[].summaryText` | string | 목록에 표시할 요약 |
| `data.solutionCards[].detailText` | string | 상세 내용. **최대 1000자**(항목별 기준) |
| `data.solutionCards[].evidence` | string 또는 `null` | 이 카드를 제안한 이유를 지표에서 인용한 한 문장. LLM 이 못 뽑으면 `null` |
| `data.modelVersion` | string | `{provider}:{model}` (예: `anthropic:claude-sonnet-4-5`) |

```json
{
  "message": "솔루션을 생성했습니다.",
  "data": {
    "solutionCards": [
      {
        "rankNo": 1,
        "title": "평일 14~17시 프로모션 진행",
        "summaryText": "비피크 시간대 방문을 늘리는 할인을 제안합니다.",
        "detailText": "오후 비피크 시간대 방문 유도를 위해...",
        "evidence": "평일 14시 매출이 30,000원으로 주말 같은 시간대(92,000원)보다 낮습니다."
      }
    ],
    "modelVersion": "anthropic:claude-sonnet-4-5"
  }
}
```

`rankNo` 는 **1·2·3 이 하나씩만** 나오고 `title` 은 200자를 넘지 않는다. ERD `solutions`
테이블의 `UNIQUE (solution_bundle_id, rank_no)` 와 `VARCHAR(200)` 을 AI 쪽에서 먼저
검증하기 때문이다(어긋나면 1회 재시도). 여기서 막지 않으면 AI 는 200 을 돌려주고
BE 가 INSERT 할 때 터진다.

**`promptVersion`은 응답에 없다.** 프롬프트 버전은 파일 안의 날짜형 `VERSION` 상수(예: `app/prompts/solution.py` 의 `VERSION = "2026-09-22"`)로 코드 내부에서만 관리하며 API로 노출하지 않는다. 프롬프트가 바뀌면 **새 파일을 만들지 않고 그 상수만 올린다** — 과거 내용은 git 히스토리로 추적한다.

**`aiInsight` 는 내리지 않는다.** 매출분석 인사이트는 7.3절의 별도 엔드포인트가 담당한다. 솔루션과 인사이트는 **LLM 을 각각 1회씩** 호출한다.

**`evidence` 는 AI 가 생성한다** (2026-09-21 결정, 그 전 서술에서 뒤집힘).

초기 설계는 `{metric, period, value}` 구조화 객체였고, 한때는 "AI 응답에서 빠졌고 Backend 가
직접 만든다"로 정리됐었다. 실제로는 **만드는 쪽이 없는 채로 남아 있었다** — API 정의서의 FE
조회 응답 예시에는 `evidence` 가 있는데, AI 는 생성하지 않고 ERD 에도 컬럼이 없었다.

최종 결정은 **AI 가 한 문장 문자열로 생성**하는 것이다. 챗봇의 `evidence`(구조화 객체, 화면
비노출, 수치 검증용)와 이름만 같고 용도가 다르다 — 솔루션 쪽은 **점주에게 보여주는 근거
문장**이다. BE 에 `solutions.evidence_text TEXT NULL` 컬럼을 요청해 둔 상태다.

> **규칙: 처방에는 근거가 붙고, 관찰에는 안 붙는다.** 인사이트에 `evidence` 를 두지 않는
> 이유도 같다 — 인사이트는 관찰이라 문장 자체가 이미 근거다.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 최종 실패 처리 |
|---|---|---|
| `422` | 필수 지표 누락 / 형식 오류 | 즉시 실패 반환 |
| `500` | 솔루션 생성 중 오류(LLM 파싱 실패 등, 1회 재시도 후에도 실패) | 실패 반환 — Backend는 SOL-05(생성 실패 상태)로 전환 |
| `502` | Claude API 호출 실패 | 위와 동일 |
| `504` | 솔루션 생성 시간 초과 | 위와 동일 |

---

### 7.3 매출분석 인사이트 — `POST /internal/v1/ai/sales-insights`

매출분석 화면(AN-01 ③ "AI가 발견했어요")에 노출할 **관찰형 인사이트**를 생성한다. 실측 집계만 입력받으며 예측값은 쓰지 않는다 — 따라서 `forecast/batch`의 3개월 게이트와 무관하게 동작한다.

`solutions/generate`와의 차이: 이 API는 "무슨 일이 일어났는가"만 서술하고 행동을 처방하지 않는다. 처방(카드 `detailText`)은 솔루션 쪽 책임이다. 이 차이 때문에 최소 데이터 기준도 솔루션보다 낮게 잡을 수 있다 — 관찰이 틀렸을 때의 위험이 처방이 틀렸을 때보다 작기 때문이다.

**호출 시점**: 고정된 시각(예: 매월 1일 00:00)이 아니라 **업로드(데이터 갱신) 이벤트**마다 호출한다. 업로드가 보통 월 1회이므로 결과적으로 월 1회 갱신되지만, 한 달에 여러 번 업로드하면 그때마다 갱신되고, 과거 데이터를 한 번에 여러 달치 올리면 그 시점에 한 번만 호출된다. 생성된 인사이트는 다음 업로드 전까지 그대로 재사용하며 매일 재호출하지 않는다.

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `storeId` | int | O | 매장 ID |
| `salesAnalysisId` | int | O | 근거가 된 `sales_analyses.id` |
| `targetMonth` | string (`YYYY-MM`) | O | 인사이트를 노출할 월 |
| `triggerType` | string | O | `UPLOAD`(업로드 후 최초 생성) / `RETRY`(생성 실패 후 재시도). 00:00 정기 갱신은 하지 않으므로 `SCHEDULED` 는 쓰지 않는다 |
| `metrics` | object | O | Backend 분석 모듈이 계산한 실측 집계(7.2절 `metrics` 와 동일 구조, `predictedSalesToday`·`reviewSummary` 제외) |
| `maxInsightCount` | int | O | 최대 생성 개수. 화면이 불릿 3개까지 표시하므로 `3` |

#### 📤 응답 (200)

| 필드 | 타입 | 설명 |
|---|---|---|
| `message` | string | 안내 문구 |
| `status` | string | `COMPLETED` / `INSUFFICIENT_DATA` |
| `data.targetMonth` | string | 요청값 그대로 |
| `data.insights[]` | array | **문자열 배열, 1~3건.** ERD `sales_ai_insights.insights` 가 JSON 배열이다 |

근거(`evidence`)는 내리지 않는다 — ERD 에 저장할 컬럼이 없다(9장 미확정 항목).

```json
{
  "message": "매출 AI 인사이트를 생성했습니다.",
  "status": "COMPLETED",
  "data": {
    "targetMonth": "2026-05",
    "insights": [
      "최근 화요일 매출이 3주 연속 감소하고 있어요.",
      "오후 3~5시는 다른 시간대보다 매출이 낮아요."
    ]
  }
}
```

데이터가 모자라면 예측과 같은 패턴으로 `200` + 업무 상태를 쓴다.

```json
{
  "message": "AI 인사이트에 필요한 데이터가 부족합니다.",
  "status": "INSUFFICIENT_DATA",
  "data": { "missingData": ["SALES_DATA"] }
}
```

#### 데이터 최소 기준

| 누적 실측 일수 | 동작 |
|---|---|
| 14일 이상 | 정상 생성 |
| 14일 미만 | Backend 가 이 API 를 호출하지 않는다. 호출되더라도 `status: "INSUFFICIENT_DATA"` 로 응답하며 **LLM 을 호출하지 않는다**(코드단 판정) |

표본이 얇으면 우연한 변동을 패턴으로 단정할 위험이 있어, 예측 모델(forecast/batch)의 3개월 기준과는 별개의 자체 기준을 둔다. 지표별 세부 기준(카테고리별·시간대별 최소 표본 등)은 9장 참고.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 최종 실패 처리 |
|---|---|---|
| `422` | 필수 지표 누락 / 형식 오류 | 즉시 실패 반환 |
| `500` | 생성 중 오류(1회 재시도 후에도 실패) | 실패 반환 — 매출분석 화면은 해당 영역만 오류 상태(AN-01 ⑤ 영역 오류 규칙) |
| `502` | Claude API 호출 실패 | 위와 동일 |
| `504` | 생성 시간 초과 | 위와 동일 |

---

### 7.4 챗봇 답변 — `POST /internal/v1/ai/chat/messages`

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `userId` / `storeId` | int | O | 사용자·매장 ID |
| `chatDate` | string | X | 대화 시점 날짜(`YYYY-MM-DD`). 모델이 "지난달" 같은 상대 기간을 절대 날짜로 바꿔 `period=CUSTOM` 으로 조회하는 데 쓴다. **없으면 이번 달만 조회하고 나머지는 증감률로 역산한다**(2026-09-22 실호출로 확인) |
| `question` | string | O | 사용자 질문 원문. **공백 제외 1~300자**(Backend 가 이미 검증하므로 AI 는 재검증하지 않는다) |
| `history` | array | X | 최근 대화 이력(세션 개념 없음, 사용자당 이력 하나). 기본값 빈 배열 |
| `history[].role` | string | O | `USER` / `ASSISTANT` (대문자 고정) |
| `history[].content` | string | O | 메시지 내용 |
| `context` | array | O | 진입 화면에서 전달된 솔루션 카드 목록. 카드 구조는 솔루션 생성 응답(7.2절 `solutionCards`)과 동일 |
| `context[].rankNo` | int | O | 카드 순서 |
| `context[].title` | string | O | 카드 제목 |
| `context[].summaryText` | string | O | 카드 요약 |
| `context[].detailText` | string | O | 카드 상세 |
| `context[].evidence` | string 또는 `null` | X | 카드 근거(있을 때만) |

```json
{
  "userId": 1,
  "storeId": 1024,
  "chatDate": "2026-06-30",
  "question": "오늘 솔루션 왜 이렇게 나왔어?",
  "history": [ { "role": "USER", "content": "지난주 매출 어땠어?" } ],
  "context": [
    {
      "rankNo": 1,
      "title": "평일 14~17시 프로모션 진행",
      "summaryText": "비피크 시간대 방문을 늘리는 할인을 제안합니다.",
      "detailText": "오후 비피크 시간대 방문 유도를 위해...",
      "evidence": null
    }
  ]
}
```

#### 📤 응답 (200, SSE 스트리밍 · 청크 단위)

실제 토큰 단위 스트리밍이다(PR #49, 2026-09-20). `answerChunk`(정상 답변 조각)와 `error`(실패) 두 종류의 이벤트가 같은 `data: {...}\n\n` 라인 형식으로 내려온다.

**정상 응답**

| 필드 | 타입 | 설명 |
|---|---|---|
| `event` | string | `answerChunk` |
| `data.content` | string | 답변 조각(토큰 단위) |
| `data.evidence` | object 또는 `null` | 직전 툴 조회로 얻은 근거 지표. 툴을 부르지 않고 답하면 계속 `null` |

```
data: {"event":"answerChunk","data":{"content":"오늘 솔루션은 오후 14~17시 매출이","evidence":null}}
data: {"event":"answerChunk","data":{"content":" 다른 시간대보다 낮아서 나온 거예요.","evidence":{"metric":"hourly_contribution","period":"14-17","value":30000}}}
data: [DONE]
```

**실패 응답 — `error` 이벤트**

| 필드 | 타입 | 설명 |
|---|---|---|
| `event` | string | `error` |
| `data.code` | string | `AI_TIMEOUT` / `AI_GENERATION_ERROR` / `AI_TOOL_ERROR` |
| `data.message` | string | 사용자에게 보여줄 안내 문구 |

```
data: {"event":"error","data":{"code":"AI_TIMEOUT","message":"응답 생성이 시간을 초과했습니다. 다시 시도해주세요."}}
data: [DONE]
```

| 코드 | 상황 | 비고 |
|---|---|---|
| `AI_TIMEOUT` | 모델 호출 타임아웃 | 예전엔 `504`로 문서화됐던 것 |
| `AI_GENERATION_ERROR` | 모델 호출 실패(Anthropic API 오류) | 예전엔 `502` 의도였으나 API 정의서엔 `500`만 있어 맞춤 |
| `AI_TOOL_ERROR` | BE 조회 툴이 2회 연속 실패 | 예전엔 실패 문구를 정상 답변처럼 `answerChunk`로 내려보냈는데, ERD `chat_messages.status`의 `FAILED` 값과 맞추려고 `error` 이벤트로 바꿨다 |

**⚠️ 왜 HTTP 오류 상태코드(422 제외) 대신 인스트림 이벤트로 바뀌었나** — `StreamingResponse`는 응답을 시작하는 순간 HTTP `200`을 이미 확정해서 내려보낸다. 스트리밍이 시작된 뒤에는 `502`·`504`·`500` 같은 HTTP 상태로 격상할 수 없어, 실패도 SSE 메시지(`event:"error"`)로만 전달한다. **이 메시지 모양은 아직 BE와 확정된 계약이 아니다** — API 정의서에 없던 새 형태라, `chat_messages.status=FAILED` 매핑 등을 BE와 함께 정해야 한다(`docs/STATE.md` 2026-09-20, Issue #48).

종료 시그널은 `data: [DONE]` 을 유지하며, `error` 이벤트 뒤에도 마지막에 내려온다. JSON 이 아니므로 **파싱 전에 먼저 확인**해야 한다.

답변은 **최대 1000토큰 미만**으로 생성한다(제품 정책 확정). 컨텍스트만으로 부족하면 LangGraph 기반 단일 에이전트가 AI→Backend 조회 툴을 직접 호출해 지표를 조회한 뒤 답변한다(v1 MVP 는 4종). 추천 질문·대화 이력 저장은 Backend 책임이며 AI 서버는 순수 답변 생성만 담당한다.

#### ⚠️ 오류 응답

| 상태코드/이벤트 | 상황 |
|---|---|
| `422` (HTTP) | 필수 필드 누락 / 형식 오류 — 스트리밍 시작 **전** 검증이라 실제 HTTP 상태로 내려간다 |
| `403` (HTTP, ⚠️ 코드 미구현) | 매출 이력 부족으로 챗봇 이용 불가(`missingData: ["INSUFFICIENT_HISTORY"]`) — 2026-09-20 기준 AI 서버 코드(`app/api/chat.py`)에는 이 체크 자체가 없다. Backend가 호출 전에 막는 구조인지, AI가 반환해야 하는지 확인 필요. 다른 엔드포인트처럼 `200`+`INSUFFICIENT_DATA`로 통일하는 방향도 논의는 됐으나 미확정 |
| `event:"error"` (`AI_TIMEOUT`) | 모델 타임아웃. HTTP 상태는 `200` 그대로, 위 응답 섹션 참고 |
| `event:"error"` (`AI_GENERATION_ERROR`) | 모델 호출 실패 |
| `event:"error"` (`AI_TOOL_ERROR`) | 조회 툴 2회 연속 실패 |


### 7.5 메뉴 사진 인식 — `POST /internal/v1/ai/menu-recognition` (v2, 설계만·미착수)

📥 요청: `storeId`(필수), `image`(필수, 메뉴판 이미지)

📤 응답 (200): `detectedItems[]` — 이름 / 가격 / 신뢰도

| 상태코드 | 상황 |
|---|---|
| `400` | 지원하지 않는 이미지 형식 |
| `422` | 인식 실패 |

---

### 7.6 리뷰 요약 배치 — `POST /internal/v1/ai/reviews/summarize` (v3, 설계만·미착수)

📥 요청: `storeId`(필수), `reviews`(필수, 크롤링된 리뷰 원문 배열)

📤 응답 (200): `sentimentSummary`, `keyPhrases`

| 상태코드 | 상황 |
|---|---|
| `422` | 분석할 리뷰 없음 |

리뷰 수집 시점에 1회만 호출해 요약을 저장하고, 챗봇·솔루션 생성은 저장된 요약만 참조한다(요청마다 원문을 주입하면 입력 토큰이 폭증하므로 배치화).

---

## 8. 설계 결과 및 기대 효과

| 관점 | 기대 효과 |
|---|---|
| 책임 분리 | Backend는 인증·저장 정책에, AI Server는 계산에 집중. 저장 한도·삭제 정책이 바뀌어도 이 계약은 변하지 않음 |
| 변경 용이성 | 예측 모델(Ridge→TimesFM-3), LLM(Claude API→로컬 vLLM) 교체 시 Backend·FE 계약 변경 최소화 — `modelVersion` 필드로만 드러남 |
| 운영 안정성 | 배치성(예측·솔루션·인사이트)과 실시간성(챗봇) 워크로드를 같은 서버가 처리하지만 API 경계가 분리돼 있어 추후 서버 분리도 가능 |
| 데이터 일관성 | LLM 에는 Backend 가 계산한 `metrics` 만 넘기고 요일·공휴일은 서비스가 `targetDate` 로 계산해 프롬프트에 넣는다. 모델이 달력을 추정하지 않는다 |
| 정확도 근거 추적 | `modelVersion` 으로 "어떤 모델이 만든 카드인지" 역추적 가능. 프롬프트 버전은 날짜형 `VERSION` 상수로 코드 내부에서만 관리(API 미노출). 숫자 단위 근거(`evidence`)는 확정 계약에서 Backend 책임으로 이동했다 |
| 신규 매장 온보딩 | forecast·solutions는 3개월 게이트로 막혀도, insights는 14일 기준만 넘으면 첫 업로드부터 매출분석 화면에 관찰형 인사이트 제공 |
| 보안 | AI 서버는 Backend 보안그룹에서만 접근 가능. 사용자 토큰은 AI 서버에 도달하지 않음 |

---

## 9. 확인·결정 필요 사항

| # | 항목 | 임시값 | 영향 |
|---|---|---|---|
| 1 | SOL-01-01 화면의 "근거" 문장을 무엇으로 만들지 | 미정 | AI 응답에 `evidence` 가 없고 ERD `solutions` 에도 컬럼이 없다. Backend 가 지표에서 생성하거나 화면에서 빼야 한다 |
| 2 | v2 날씨 데이터를 `dailySales`에 포함할지 별도 필드로 받을지 | 검토중 | 예측 모델 확장 시 요청 스키마 변경 범위 |
| 3 | `categoryBreakdown`/`hourlyProfile` `unit`·`aggregation` 명시 여부 | 미정 | 값이 합계인지 평균인지 Backend 가 대조 검증할 때 필요 |
| 4 | 챗봇 일별 질문 횟수 제한 | 미정 | 미확정 시 LLM 비용 통제·남용 방지 장치 없음 |
| 5 | `sales-insights` 지표별 세부 최소 기준(`hourlyProfile`/`categoryBreakdown` 등) | 전체 14일 공통 | 지표마다 안정적으로 보이는 데 필요한 기간이 다를 수 있음(요일 패턴은 최소 2~3주 등) |
| 6 | 매출분석 "직접 설정" 임의 기간의 인사이트 지원 여부 | v1 미지원 | 지원 시 조회당 LLM 호출이 필요해 표준 기간(오늘/이번주/이번달) 배치 방식과 다른 정책이 필요 |
