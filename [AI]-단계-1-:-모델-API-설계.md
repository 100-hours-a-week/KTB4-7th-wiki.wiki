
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
| 매출분석 화면 AI 인사이트 | `insights/generate`로 관찰형 인사이트 생성(AN-01 ③ "AI가 발견했어요"). 실측 집계만 입력받아 forecast 이력과 무관하게 동작하며, 최소 표본(14일) 기준만 넘으면 신규 매장도 첫 업로드부터 이용 가능 |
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
| 매출 예측 배치 | 동기 HTTP | 업로드 시 1회만 호출, 결과를 즉시 DB(`SALES_PREDICTION`)에 저장해야 함 |
| 솔루션 생성 | 동기 HTTP | 업로드 직후·매일 00:00 트리거되는 짧은 계산, 응답을 즉시 `SOLUTION_BUNDLE`에 저장 |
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
- 이 구간의 사용자 공백은 `insights/generate`(7.3절)가 메운다. 이 API는 forecast 이력과 무관하게, 실측 집계만으로 동작하는 **자체 최소 기준(14일)**을 따로 둔다 — 두 기준이 다른 이유는 "모델 학습 요구사항"(forecast)과 "패턴 판단에 필요한 최소 표본"(insights)이 서로 다른 문제이기 때문이다.

---

## 4. 전체 API 구성

| 엔드포인트 | 메서드 | 기능 | 버전 |
|---|---|---|---|
| `/internal/ai/forecast/batch` | POST | 마지막 데이터 다음 날부터 35일 일별 매출 예측 일괄 생성 (업로드 시 1회, 이력 조건 충족 매장만) | v1 |
| `/internal/ai/solutions/generate` | POST | 오늘의 솔루션 카드 최대 3장 + 인사이트 생성 (업로드 직후 + 매일 00:00, `dailySales` 3개월 이상만) | v1 |
| `/internal/ai/insights/generate` | POST | 매출분석 화면용 관찰형 인사이트 최대 3건 생성 (업로드 시점마다, `dataDays` 14일 이상) | v1 |
| `/internal/ai/chat/messages` | POST | 챗봇 질문 답변 생성 (SSE 스트리밍) | v1 |
| `/internal/ai/menu-recognition` | POST | 메뉴판 사진에서 이름·가격 인식 | v2 |
| `/internal/ai/reviews/summarize` | POST | 리뷰 감성 요약 배치 생성 | v3 |

### AI → BE API (챗봇 에이전트 툴)

챗봇이 답변 중 필요한 지표를 직접 조회하는 6개 툴. BE 분석 모듈의 사전 집계 테이블을 조회하며, 매출분석 화면과 계산 로직을 공유한다.

| 엔드포인트 | 메서드 | 기능 | 버전 |
|---|---|---|---|
| `/internal/v1/sales/summary` | GET | 기간 매출 요약·전기 대비 증감 | v1 |
| `/internal/v1/sales/categories` | GET | 카테고리·상품별 기여도 | v1 |
| `/internal/v1/sales/hourly-profile` | GET | 요일 × 시간 매출 분포 | v1 |
| `/internal/v1/forecast` | GET | 저장된 일별 예측 조회 | v1 |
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
    BE->>AI: POST /internal/ai/forecast/batch (dailySales, forecastStartDate)
    AI-->>BE: 200 OK (predictions 35건) 또는 INSUFFICIENT_HISTORY
    BE->>DB: SALES_PREDICTION 저장

    alt 이력 조건 충족
        BE->>AI: POST /internal/ai/solutions/generate (triggerType=UPLOAD)
        AI-->>BE: 200 OK (solutionCards, aiInsight)
        BE->>DB: SOLUTION_BUNDLE 저장
        Note over BE,AI: 매일 00:00 — 전일 실적 조회 후 solutions/generate 재호출(SCHEDULED)
    else 이력 부족 (INSUFFICIENT_HISTORY)
        Note over BE,AI: solutions/generate 생략 · 챗봇 차단
    end

    opt dataDays 14일 이상
        BE->>AI: POST /internal/ai/insights/generate (실측 집계만)
        AI-->>BE: 200 OK (insights)
        BE->>DB: 인사이트 저장
        Note over BE,AI: 다음 업로드 전까지 재사용 — 매일 재호출하지 않음
    end

    FE->>BE: GET /solutions/today (화면용 별도 API)
    BE-->>FE: solutionCards를 문장형 evidence로 가공해 반환

    Note over FE,AI: 챗봇 질의응답
    FE->>BE: 챗봇 질문 전송
    BE->>AI: POST /internal/ai/chat/messages (question, context)

    opt 컨텍스트만으로 답변 불가
        AI->>BE: GET /internal/v1/sales/... (툴 6종 중 필요한 것 호출)
        BE-->>AI: 지표 반환
    end

    AI-->>BE: SSE 토큰 스트리밍
    BE-->>FE: SSE 중계
```

1. Client가 매출을 업로드하면 Backend가 사용자 인증과 매장 소유권을 검증한 뒤 AI Server에 내부 API를 호출한다.
2. 예측은 업로드 시 1회만 호출되고, 결과가 DB에 저장된 뒤로는 조회만 이뤄진다.
3. 솔루션 생성은 이력 조건(3.3절)을 충족한 매장에 한해 업로드 직후 1회 + 매일 00:00 재호출된다. 이때 Backend는 전일(작일) 00:00:00~23:59:59 매출 실적을 조회해 예측 모델 출력과 함께 전달한다. 이력 조건을 못 채우면 이 호출 자체를 생략하고 챗봇도 차단한다.
4. 매출분석 인사이트는 예측 이력과 무관하게, 실측 집계의 `dataDays`가 14일 이상이면 업로드 시점마다 생성된다. 매일 재호출하지 않고 다음 업로드 전까지 그대로 재사용한다.
5. AI Server가 생성한 예측·솔루션·인사이트 결과를 Backend가 저장한 뒤 FE 전용 API로 가공해 제공한다.
6. Client의 챗봇 질의는 Backend를 거쳐 AI Server(`chat/messages`)로 전달된다. AI Server는 전달받은 컨텍스트만으로 답변이 부족하면 Backend의 조회 툴 6종을 직접 호출해 지표를 확인한다.
7. AI Server가 생성한 답변은 토큰 단위로 스트리밍되며, Backend는 이를 그대로 Client에 중계한다.

---

## 6. 공통 계약

### 6.1 연결 정보

| 항목 | 내용 |
|---|---|
| 배치 위치 | 별도 EC2 (Backend와 분리, 장애 격리 목적) |
| 인바운드 허용 | Backend 보안그룹에서만 허용 — AI 서버는 외부에 노출되지 않음 |
| Content-Type | `application/json` (SSE 응답만 `text/event-stream`) |
| 인증 헤더 | `X-Internal-Api-Key: <서버간 인증키>` — mTLS 대비 확정 필요(9장 참고) |
| 성공 상태 | `200` |
| 실패 상태 | `400`, `401`, `403`, `422`, `429`, `500`, `502`, `504` |

### 6.2 인증 및 인가

Backend → AI Server 호출은 내부 서비스 간 통신으로 한정한다.

```http
X-Internal-Api-Key: <service_token>
```

- Backend가 사용자 인증과 매장 접근 권한을 먼저 검증한다.
- AI Server는 사용자 로그인 토큰을 받지도, 해석하지도 않는다. 허용된 Backend 요청인지만 검증한다.
- 사용자 권한 정책은 Backend에 집중해 두 서비스에서 권한 로직이 중복·불일치하는 것을 방지한다.

### 6.3 공통 성공 응답 형식

모든 응답은 최상위에 `success`(boolean)를 포함한다. 성공 시 `success: true` + 엔드포인트별 `status`(도메인 상태, 있는 경우만) + 데이터, 실패 시 `success: false` + `error` 객체(6.4절). 상세 형식은 7장 각 절 참고.

### 6.4 공통 오류 응답 형식

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "요청 필드가 스키마와 일치하지 않습니다.",
    "traceId": "b213ceca-c231-4f10-bff5-cc67b4737213"
  }
}
```

| HTTP 상태 | 의미 |
|---|---|
| `400` | 잘못된 요청 (JSON 형식 오류) |
| `401` | 서비스 토큰 누락 또는 검증 실패 |
| `403` | 허용되지 않은 호출 주체 |
| `422` | 필수 필드 누락 / 값 형식 오류 / 비즈니스 로직상 처리 불가(예: 컨텍스트 구성에 필요한 데이터 없음) |
| `429` | 처리 동시성 또는 LLM API 호출 제한 초과 |
| `500` | AI 서버 내부 오류 |
| `502` | 모델 공급자(Claude API 등) 호출 실패 |
| `504` | 처리 시간 초과 |

`traceId`는 장애 추적용으로 모든 오류 응답에 포함한다.

### 6.5 필드 규칙

- 모든 JSON 필드는 `camelCase`를 쓴다.
- 숫자 ID(`storeId`, `uploadId`, `salesAnalysisId` 등)는 안전한 양의 정수를 쓴다.
- 정의되지 않은 요청 필드는 허용하지 않는다(스키마 외 필드가 오면 `422`).

---

## 7. 상세 API 명세

### 7.1 매출 예측 배치 — `POST /internal/ai/forecast/batch`

#### 모델 근거

| 항목 | 내용 |
|---|---|
| 채택 모델 | **Ridge (alpha=5)** — `OneHotEncoder(dow)` + `StandardScaler` + `Ridge` |
| 예측 방식 | **35일 direct 예측** — lag 피처 배제(재귀형 예측의 오차 누적을 원천 차단). 35일 전부 예측 시작 달의 직전 달 집계로 피처를 고정한다(3.3절) |
| 피처 (7종, 전부 예측 시점에 이미 확정된 값만 사용) | `dow`, `is_offday`(주말 ∪ 공휴일), `is_holiday_weekday`(주말과 겹치지 않는 공휴일), `day_of_month`, `prev_month_mean`, `prev_month_dow_mean`, `prev_growth` — 주말·공휴일을 각각 플래그로 두면 겹치는 날이 이중 계상된다(단계2 §5.11) |
| 예측 대상 | 일별 **메뉴 매출**(비메뉴 제외) 35일치. **시간대·메뉴별 예측 없음** |
| 학습 데이터 | 누적 전체 `dailySales`. 업로드마다 재학습한다 |
| 이력 조건 | 시작 달의 직전 두 달 완전 + 학습 행 60행 이상(첫 데이터 월 제외) — 3.3절 |
| 추론 비용 | 1초 미만, CPU만으로 충분 — 병목은 모델이 아니라 데이터 전달·전처리 구간 |
| 서비스 흐름 | 업로드 시 재학습 → 35일 예측을 DB에 저장 / 조회 요청 시엔 재계산 없이 DB 조회만 |

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `storeId` | int | O | 매장 ID |
| `uploadId` | int | O | 이번 업로드 건 ID |
| `forecastStartDate` | string (`YYYY-MM-DD`) | O | 예측 시작일. `dailySales`의 마지막 날짜 + 1일이어야 한다(다르면 `422`) |
| `dailySales` | array | O | 누적 전체 일별 메뉴 매출 집계. 날짜 오름차순·연속(3.3절) |
| `dailySales[].date` | string (`YYYY-MM-DD`) | O | 매출 발생일 (자정 기준 `calendar_date` — POS 화면과 대조 가능하도록 통일) |
| `dailySales[].amount` | int (원) | O | 해당일 메뉴 매출(`menu_net_amount`) |
| `dailySales[].orderCnt` | int | O | 해당일 유효 주문 수. 현재 모델 피처로는 미사용 — 추후 피처 확장 대비 스키마에 유지 |

```json
{
  "storeId": 1024,
  "uploadId": 583,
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
| `status` | string | — | `SUCCESS` / `INSUFFICIENT_HISTORY` |
| `forecastStartDate` | string | 요청값 그대로 | 예측 시작일 |
| `forecastEndDate` | string | 시작일 + 34일 | 예측 종료일 |
| `horizonDays` | int | 고정 | `35` |
| `predictions[]` | array | Ridge 모델 추론 결과 | **35건** |
| `predictions[].date` | string | — | 예측 대상일 |
| `predictions[].predictedAmount` | int | Ridge 추론값 | 해당일 예측 메뉴 매출(원) |
| `predictions[].isHoliday` | boolean | `holidays.KR` 판정 | (v2) 해당 예측일의 공휴일 여부. Backend는 이 값을 `SALES_PREDICTION`에 함께 저장해두고, `solutions/generate` 호출 시 `context.isHoliday`에 그대로 재사용한다(판정 소스 이원화 방지) |
| `modelVersion` | string | — | `ridge_v2` |

```json
{
  "status": "SUCCESS",
  "forecastStartDate": "2026-09-01",
  "forecastEndDate": "2026-10-05",
  "horizonDays": 35,
  "predictions": [
    { "date": "2026-09-01", "predictedAmount": 1180000, "isHoliday": false },
    { "date": "2026-10-05", "predictedAmount": 1240000, "isHoliday": false }
  ],
  "modelVersion": "ridge_v2"
}
```

**월 합계·요일 평균은 AI가 계산하지 않는다.** 저장된 일별 예측을 Backend 분석 모듈이 집계한다.
- 35일 예측은 두 달에 걸치고, 다음 업로드 때 겹치는 4~7일이 새 예측으로 교체된다. AI가 한 번 계산해 넘긴 합계는 그 시점에 낡으므로, **저장된 일별 값에서 매번 다시 집계해야 화면과 DB가 일치**한다.
- 전월 대비 증감률에 필요한 전월 실측 합계도 Backend의 일별 집계 테이블에 있다.
- 3단계 모듈 책임(집계는 BE 분석 모듈, AI는 계산 결과만 반환)과도 맞는다.

#### 예측 기간 겹침 처리

업로드마다 35일이 새로 내려가므로 직전 예측과 최대 7일이 겹친다(예: 8/31까지 업로드 → 9/1\~10/5, 9/30까지 업로드 → 10/1\~11/4). **같은 날짜는 최신 업로드의 예측으로 교체**한다.

또 예측 시작일은 업로드 날짜가 아니라 데이터 마지막 날 + 1일이므로, 늦게 업로드하면 이미 지난 날짜의 예측이 함께 내려간다(10/3에 9월 데이터 업로드 → 10/1\~10/2 포함). **저장은 그대로 하고 화면·솔루션에서는 오늘 이후 날짜만 사용**한다.

#### 이력 부족 시 (200, `INSUFFICIENT_HISTORY`)

| 조건 | 동작 |
|---|---|
| 시작 달의 직전 두 달 완전 + 학습 행 60행 이상 | 정상 예측 |
| 둘 중 하나라도 미충족 | 예측 불가. `status: "INSUFFICIENT_HISTORY"`, `predictions: []` |

```json
{
  "status": "INSUFFICIENT_HISTORY",
  "forecastStartDate": "2026-03-01",
  "incompleteMonths": [],
  "requiredTrainingRows": 60,
  "providedTrainingRows": 59,
  "predictions": []
}
```

첫 업로드에 이력이 모자라면 이 경로를 탄다(과거 데이터를 충분히 한 번에 올리면 첫 업로드부터 정상 예측이 가능하다). Backend는 이 응답을 받으면 `solutions/generate` 호출과 챗봇 사용을 차단하고(3.3절), 매출분석 화면용 `insights/generate`(7.3절)만 호출한다.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 재시도 | 최종 실패 처리 |
|---|---|---|---|
| `422` | 필수 데이터 누락 / 형식 오류 / `forecastStartDate`가 `dailySales` 마지막 날짜 + 1일이 아님 / `dailySales` 날짜 누락·중복·역순 | 재시도 안 함(재시도해도 동일하게 실패) | 즉시 실패 처리 → Backend가 재업로드 유도 |
| `500` | 예측 처리 중 오류 | 1~2회 재시도 | 재시도 소진 시 "서버 처리 실패"로 Backend에 반환 |
| `504` | 예측 처리 시간 초과 | 1~2회 재시도 | 재시도 소진 시 "분석 엔진 오류"로 Backend에 반환 |

---

### 7.2 솔루션 생성 — `POST /internal/ai/solutions/generate`

원본 거래 데이터가 아니라 Backend가 미리 계산한 지표만 전달한다(환각 방지, 입력 토큰 절감). v1의 생성 모델은 **Claude API**(`claude-sonnet-4-5` — 실측 검증한 버전)를 쓴다. v2에서 로컬 vLLM(qwen3-14b 등)으로 전환을 검토 중이나 이 계약 자체는 바뀌지 않는다.

**`dailySales` 3개월 미만 매장은 이 API를 호출하지 않는다(3.3절).** 매출분석 화면용 관찰형 인사이트는 `insights/generate`(7.3절)가 별도로 제공한다.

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
| `context` | object | O | 오늘 맥락(달력 사실만, 매출 집계는 `metrics`가 담당) |
| `context.dayOfWeek` | string | O | `MON`~`SUN` |
| `context.isWeekend` | boolean | O | 주말 여부. Ridge 모델의 `is_weekend` 피처가 지배적 요인으로 확인된 것과 같은 이유로, LLM에도 명시 전달(날짜 문자열에서 요일을 유추시키지 않음) |
| `context.isHoliday` | boolean | X (v2) | 공휴일 여부. **v1 미포함.** v2에서 추가 시 예측 모델(`holidays.KR`) 판정과 동일 소스를 쓰거나, forecast/batch 응답에 노출된 값을 그대로 재사용해 Backend·AI 판정이 어긋나지 않도록 한다 |
| `context.dataBasisPeriod` | string (`YYYY-MM-DD`) | O | `metrics`가 어느 날짜 실적을 기준으로 계산됐는지. `SCHEDULED`면 전일 날짜 |
| `metrics` | object | O | Backend 분석 모듈이 계산한 지표 묶음 |
| `metrics.salesSummary` | object | O | `dataBasisPeriod` 하루 기준 매출 요약 |
| `metrics.salesSummary.netSales` | int | O | 해당일 순매출(원) |
| `metrics.salesSummary.vsPrevPeriod` | float | O | 전일 대비 증감율 |
| `metrics.predictedSalesToday` | int | X | `targetDate` 예측 매출(원). `targetDate`가 저장된 예측 구간을 벗어난 경우(예: 새 업로드 전 월 경계) 이 필드가 없음. `dailySales` 3개월 미만 매장은 애초에 이 API를 호출하지 않으므로 이 사유로는 발생하지 않는다(3.3절) |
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

  "context": {
    "dayOfWeek": "MON",
    "isWeekend": false,
    "isHoliday": false,
    "dataBasisPeriod": "2026-08-30"
  },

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
| `status` | string | `SUCCESS` |
| `targetDate` | string | 요청값 그대로 |
| `solutionCards[]` | array | **최대 3개**(제품 정책 확정 사항) |
| `solutionCards[].rank` | int | 우선순위 1~3 |
| `solutionCards[].title` | string | 요약 제목(한 줄) |
| `solutionCards[].evidence` | object | 근거 지표(구조화) — Backend가 FE용 문장으로 가공 |
| `solutionCards[].evidence.metric` | string | 근거로 쓴 지표 종류 (`hourly_contribution` 등) |
| `solutionCards[].evidence.dayType` | string | 시간대 근거일 때 `WEEKDAY`/`WEEKEND` |
| `solutionCards[].evidence.period` | string | 근거 구간(예: `"14-17"`) |
| `solutionCards[].evidence.value` | number | 근거 수치 |
| `solutionCards[].detailContent` | string | 상세 내용. **최대 1000자**(제품 정책 확정 — 초과분은 이 응답 단계에서 이미 잘려 있어야 함) |
| `aiInsight` | string | 한 줄 인사이트 |
| `modelVersion` | string | `claude-sonnet-4-5` |
| `promptVersion` | string | 프롬프트 버전 |

```json
{
  "status": "SUCCESS",
  "targetDate": "2026-08-31",
  "solutionCards": [
    {
      "rank": 1,
      "title": "평일 14~17시 프로모션 진행",
      "evidence": { "metric": "hourly_contribution", "dayType": "WEEKDAY", "period": "14-17", "value": 30000 },
      "detailContent": "오후 비피크 시간대 방문 유도를 위해..."
    }
  ],
  "aiInsight": "이번 달 매출은 지난달 대비 12% 감소했습니다.",
  "modelVersion": "claude-sonnet-4-5",
  "promptVersion": "v3"
}
```

`solutionId`·`bundleId`는 이 응답에 없다 — Backend가 저장할 때 부여하는 DB PK이며, AI 서버는 상태 없는(stateless) 계산만 담당한다.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 최종 실패 처리 |
|---|---|---|
| `422` | 필수 지표 누락 / 형식 오류 | 즉시 실패 반환 |
| `500` | 솔루션 생성 중 오류(LLM 파싱 실패 등, 1회 재시도 후에도 실패) | 실패 반환 — Backend는 SOL-05(생성 실패 상태)로 전환 |
| `502` | Claude API 호출 실패 | 위와 동일 |
| `504` | 솔루션 생성 시간 초과 | 위와 동일 |

---

### 7.3 매출분석 인사이트 — `POST /internal/ai/insights/generate`

매출분석 화면(AN-01 ③ "AI가 발견했어요")에 노출할 **관찰형 인사이트**를 생성한다. 실측 집계만 입력받으며 예측값은 쓰지 않는다 — 따라서 `forecast/batch`의 3개월 게이트와 무관하게 동작한다.

`solutions/generate`와의 차이: 이 API는 "무슨 일이 일어났는가"만 서술하고 행동을 처방하지 않는다. 처방(카드 `detailContent`)은 솔루션 쪽 책임이다. 이 차이 때문에 최소 데이터 기준도 솔루션보다 낮게 잡을 수 있다 — 관찰이 틀렸을 때의 위험이 처방이 틀렸을 때보다 작기 때문이다.

**호출 시점**: 고정된 시각(예: 매월 1일 00:00)이 아니라 **업로드(데이터 갱신) 이벤트**마다 호출한다. 업로드가 보통 월 1회이므로 결과적으로 월 1회 갱신되지만, 한 달에 여러 번 업로드하면 그때마다 갱신되고, 과거 데이터를 한 번에 여러 달치 올리면 그 시점에 한 번만 호출된다. 생성된 인사이트는 다음 업로드 전까지 그대로 재사용하며 매일 재호출하지 않는다.

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `storeId` | int | O | 매장 ID |
| `uploadId` | int | O | 이번 업로드 건 ID(재호출 시점 식별용) |
| `dataDays` | int | O | 누적 실측 데이터가 존재하는 일수. 최소 기준 판정에 사용 |
| `metrics` | object | O | Backend 분석 모듈이 계산한 실측 집계(7.2절 `metrics`와 동일 구조, `predictedSalesToday`·`reviewSummary` 제외) |

#### 📤 응답 (200)

| 필드 | 타입 | 설명 |
|---|---|---|
| `status` | string | `SUCCESS` / `INSUFFICIENT_DATA` |
| `insights[]` | array | **최대 3건**. `dataDays`가 기준 미달이면 빈 배열 |
| `insights[].text` | string | 관찰 문장(한 줄) |
| `insights[].evidence` | object | 근거 지표 — 7.2절 `solutionCards[].evidence`와 동일 구조 |
| `modelVersion` | string | `claude-sonnet-4-5` |
| `promptVersion` | string | 프롬프트 버전 |

```json
{
  "status": "SUCCESS",
  "insights": [
    {
      "text": "최근 화요일 매출이 3주 연속 감소하고 있어요.",
      "evidence": { "metric": "dow_trend", "period": "TUE", "value": -0.184 }
    }
  ],
  "modelVersion": "claude-sonnet-4-5",
  "promptVersion": "v1"
}
```

#### 데이터 최소 기준

| `dataDays` | 동작 |
|---|---|
| 14일 이상 | 정상 생성 |
| 14일 미만 | `status: "INSUFFICIENT_DATA"`, `insights: []` — **LLM을 호출하지 않는다**(코드단 판정) |

표본이 얇으면 우연한 변동을 패턴으로 단정할 위험이 있어, 예측 모델(forecast/batch)의 3개월 기준과는 별개의 자체 기준을 둔다. 지표별 세부 기준(카테고리별·시간대별 최소 표본 등)은 9장 참고.

#### ⚠️ 오류 응답

| 상태코드 | 상황 | 최종 실패 처리 |
|---|---|---|
| `422` | 필수 지표 누락 / 형식 오류 | 즉시 실패 반환 |
| `500` | 생성 중 오류(1회 재시도 후에도 실패) | 실패 반환 — 매출분석 화면은 해당 영역만 오류 상태(AN-01 ⑤ 영역 오류 규칙) |
| `502` | Claude API 호출 실패 | 위와 동일 |
| `504` | 생성 시간 초과 | 위와 동일 |

---

### 7.4 챗봇 답변 — `POST /internal/ai/chat/messages`

#### 📥 요청

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `userId` / `storeId` | int | O | 사용자·매장 ID |
| `question` | string | O | 사용자 질문 원문. **최대 300토큰**(제품 정책 확정) |
| `history` | array | X | 최근 대화 이력(세션 개념 없음, 사용자당 이력 하나) |
| `context` | object | O | 진입 화면에서 전달된 솔루션 컨텍스트 |
| `context.type` | string | O | `SOLUTION_SUMMARY`(SOL-01) / `SOLUTION_DETAIL`(SOL-02) / `SAVED_SOLUTION`(SOL-04) |
| `context.content` | string | O | 해당 화면에서 보고 있던 솔루션 내용 |

```json
{
  "userId": 1,
  "storeId": 1024,
  "question": "오늘 솔루션 왜 이렇게 나왔어?",
  "history": [ { "role": "user", "content": "지난주 매출 어땠어?" } ],
  "context": { "type": "SOLUTION_DETAIL", "content": "오늘 생성된 솔루션 상세보기(SOL-02) 전체 내용" }
}
```

#### 📤 응답 (200, SSE 스트리밍 · 청크 단위)

| 필드 | 타입 | 설명 |
|---|---|---|
| `answerChunk` | string | 토큰 단위 답변 조각 |
| `evidence` | object 또는 `null` | 해당 조각의 근거 지표(있을 때만) |

```
data: {"answerChunk":"오늘 솔루션은 오후 14~17시 매출이","evidence":null}
data: {"answerChunk":" 다른 시간대보다 낮아서 나온 거예요.","evidence":{"metric":"hourly_contribution","period":"14-17","value":30000}}
data: [DONE]
```

답변은 **최대 1000토큰 미만**으로 생성한다(제품 정책 확정). 컨텍스트만으로 부족하면 LangGraph 기반 단일 에이전트가 AI→Backend 조회 툴 6종을 직접 호출해 지표를 조회한 뒤 답변한다. 추천 질문·대화 이력 저장은 Backend 책임이며 AI 서버는 순수 답변 생성만 담당한다.

#### ⚠️ 오류 응답

| 상태코드 | 상황 |
|---|---|
| `400` | 질문 형식 오류 |
| `422` | 매출 데이터가 없어 컨텍스트 구성 불가 |
| `502` | 모델 공급자 호출 실패 |
| `504` | 응답 생성 시간 초과 |
| `500` | 답변 생성 실패 |


### 7.5 메뉴 사진 인식 — `POST /internal/ai/menu-recognition` (v2, 설계만·미착수)

📥 요청: `storeId`(필수), `image`(필수, 메뉴판 이미지)

📤 응답 (200): `detectedItems[]` — 이름 / 가격 / 신뢰도

| 상태코드 | 상황 |
|---|---|
| `400` | 지원하지 않는 이미지 형식 |
| `422` | 인식 실패 |

---

### 7.6 리뷰 요약 배치 — `POST /internal/ai/reviews/summarize` (v3, 설계만·미착수)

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
| 데이터 일관성 | `context`(달력 사실)와 `metrics`(매출 집계)를 분리해 LLM이 임의로 요일·공휴일을 추정하지 않도록 강제 |
| 정확도 근거 추적 | `evidence` 구조화 + `traceId`로 "이 카드가 왜 나왔는지"를 숫자 단위까지 역추적 가능 |
| 신규 매장 온보딩 | forecast·solutions는 3개월 게이트로 막혀도, insights는 14일 기준만 넘으면 첫 업로드부터 매출분석 화면에 관찰형 인사이트 제공 |
| 보안 | AI 서버는 Backend SG에서만 접근 가능, 서비스 토큰으로만 인증. 사용자 토큰은 AI 서버에 도달하지 않음 |

---

## 9. 확인·결정 필요 사항

| # | 항목 | 임시값 | 영향 |
|---|---|---|---|
| 1 | 인증 헤더 방식 (`X-Internal-Api-Key` vs mTLS) | `X-Internal-Api-Key` | 서버간 통신 보안 수준 |
| 2 | v2 날씨 데이터를 `dailySales`에 포함할지 별도 필드로 받을지 | 검토중 | 예측 모델 확장 시 요청 스키마 변경 범위 |
| 3 | `categoryBreakdown`/`hourlyProfile` `unit`·`aggregation` 명시 여부 | 미정 | `evidence.value`가 합계인지 평균인지 Backend가 대조 검증할 때 필요 |
| 4 | 챗봇 일별 질문 횟수 제한 | 미정 | 미확정 시 LLM 비용 통제·남용 방지 장치 없음 |
| 5 | `insights/generate` 지표별 세부 최소 기준(`hourlyProfile`/`categoryBreakdown` 등) | 전체 14일 공통 | 지표마다 안정적으로 보이는 데 필요한 기간이 다를 수 있음(요일 패턴은 최소 2~3주 등) |
| 6 | 매출분석 "직접 설정" 임의 기간의 인사이트 지원 여부 | v1 미지원 | 지원 시 조회당 LLM 호출이 필요해 표준 기간(오늘/이번주/이번달) 배치 방식과 다른 정책이 필요 |
