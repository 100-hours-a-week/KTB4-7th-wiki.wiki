# 1단계 — 모델 API 설계

> [API 명세서 스프레드시트 바로가기](https://docs.google.com/spreadsheets/d/1rmT9X-Z9pL4gB3M1ZuHCPky8Lvoq0sL9T687qhKlgKQ)

맴매의 AI는 **예측(그 달의 일별 매출 예상 수치)** 과 **솔루션 생성(오늘의 카드 + AI 인사이트)** 을 별도 모듈로 나눠 담당한다. 매출 원본은 월 중에 바뀌지 않으므로 예측은 업로드 시 1번만 배치로 계산하고, 솔루션은 업로드 직후·매일 00:00 두 번 생성한다. MVP(v1)에서 모든 호출은 동기(즉시 응답)다.

---

## 1. 설계한 API의 엔드포인트 목록과 기능 설명

### BE → AI API

| 엔드포인트 | 메서드 | 기능 | 버전 |
|---|---|---|---|
| `/internal/ai/forecast/batch` | POST | 그 달 일별 매출 예측 일괄 생성 (업로드 시 1회) | v1 |
| `/internal/ai/solutions/generate` | POST | 오늘의 솔루션 카드 3장 + AI 인사이트 생성 (업로드 직후 + 매일 00:00) | v1 |
| `/internal/ai/chat/messages` | POST | 챗봇 질문 답변 생성 (SSE 스트리밍) | v1 |
| `/internal/ai/menu-recognition` | POST | 메뉴판 사진에서 이름·가격 인식 | v2 |
| `/internal/ai/reviews/summarize` | POST | 리뷰 감성 요약 배치 생성 | v3 |

### AI → BE API (챗봇 에이전트 툴)

챗봇이 답변 중 필요한 지표를 직접 조회하는 6개 툴. BE 분석 모듈의 사전 집계 테이블을 조회하며, 매출분석(CO) 화면과 계산 로직을 공유한다.

| 엔드포인트 | 메서드 | 기능 |
|---|---|---|
| `/internal/v1/sales/summary` | GET | 기간 매출 요약·전기 대비 증감 |
| `/internal/v1/sales/categories` | GET | 카테고리·상품별 기여도 |
| `/internal/v1/sales/hourly-profile` | GET | 요일 × 시간 매출 분포 |
| `/internal/v1/forecast` | GET | 저장된 일별 예측 조회 |
| `/internal/v1/profit` | GET | 고정비 반영 순이익 |
| `/internal/v1/reviews/summary` | GET | 저장된 리뷰 감성 요약 |

---

## 2. API의 입력(JSON)과 출력 형식

### 📌 (1) 매출 예측 배치 — `POST /internal/ai/forecast/batch`

📥 **입력**
```json
{
  "storeId": 1024,
  "uploadId": 583,
  "targetMonth": "2026-08",
  "salesRecords": [
    { "orderDatetime": "2026-08-01T12:03:00+09:00", "menuName": "아메리카노", "quantity": 2, "amount": 9000 }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| storeId | int | O | 매장 ID |
| uploadId | int | O | 이번 업로드 건 ID |
| targetMonth | string | O | 예측 대상 월 (YYYY-MM) |
| salesRecords | array | O | 전처리·정형화가 끝난 월간 거래 데이터 |

📤 **출력 (200)**
```json
{
  "status": "SUCCESS",
  "predictions": [
    { "date": "2026-08-01", "predictedAmount": 380000 },
    { "date": "2026-08-02", "predictedAmount": 405000 }
  ],
  "modelVersion": "ridge_v1"
}
```

⚠️ **에러 응답**

| 상태코드 | 상황 |
|---|---|
| 422 | 필수 데이터 누락 / 형식 오류 |
| 500 | 예측 처리 중 오류 |
| 504 | 예측 처리 시간 초과 |

---

### 📌 (2) 솔루션 생성 — `POST /internal/ai/solutions/generate`

원본 거래 데이터가 아니라 BE가 미리 계산한 지표만 전달한다(환각 방지, 입력 토큰 절감).

📥 **입력**
```json
{
  "storeId": 1024,
  "targetDate": "2026-08-31",
  "triggerType": "UPLOAD",
  "metrics": {
    "salesSummary": { "netSales": 11836000, "vsPrevPeriod": -0.12 },
    "predictedSalesToday": 410000,
    "hourlyProfile": [ { "hour": 14, "amount": 30000 } ],
    "categoryBreakdown": [ { "name": "커피", "share": 0.62 } ]
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| storeId | int | O | 매장 ID |
| targetDate | string | O | 솔루션 생성 대상 날짜 (YYYY-MM-DD) |
| triggerType | string | O | `UPLOAD`(업로드 직후 1회) / `SCHEDULED`(매일 00:00) |
| metrics | object | O | BE 분석 모듈이 계산한 지표 묶음 (매출요약·오늘 예측 매출·시간대·카테고리 등) |

📤 **출력 (200)**
```json
{
  "status": "SUCCESS",
  "targetDate": "2026-08-31",
  "solutionCards": [
    {
      "rank": 1,
      "title": "평일 14~17시 프로모션 진행",
      "evidence": { "metric": "hourly_contribution", "period": "14-17", "value": 30000 },
      "detailContent": "오후 비피크 시간대 방문 유도를 위해..."
    }
  ],
  "aiInsight": "이번 달 매출은 지난달 대비 12% 감소했습니다.",
  "modelVersion": "claude-x",
  "promptVersion": "v3"
}
```

⚠️ **에러 응답**

| 상태코드 | 상황 |
|---|---|
| 422 | 필수 지표 누락 / 형식 오류 |
| 500 | 솔루션 생성 중 오류 |
| 504 | 솔루션 생성 시간 초과 |

---

### 📌 (3) 챗봇 답변 — `POST /internal/ai/chat/messages`

📥 **입력**
```json
{
  "userId": 1,
  "storeId": 1024,
  "question": "오늘 솔루션 왜 이렇게 나왔어?",
  "history": [ { "role": "user", "content": "지난주 매출 어땠어?" } ],
  "context": "오늘 생성된 솔루션 상세보기(SOL-02) 전체 내용"
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId / storeId | int | O | 사용자·매장 ID |
| question | string | O | 사용자 질문 원문 (최대 300토큰) |
| history | array | X | 최근 대화 이력 (세션 개념 없음, 사용자당 이력 하나) |
| context | string | O | 오늘의 솔루션 상세보기 내용 |

📤 **출력 (200, SSE 스트리밍 · 청크 단위)**
```json
{ "answerChunk": "오늘 솔루션 상세보기 기준으로는...", "evidence": { "metric": "sales_summary", "period": "2026-08", "value": -0.12 } }
```

컨텍스트만으로 부족하면 LangGraph 기반 단일 에이전트가 위 1장의 AI → BE 툴 6종을 직접 호출해 지표를 조회한 뒤 답변한다.

⚠️ **에러 응답**

| 상태코드 | 상황 |
|---|---|
| 400 | 질문 형식 오류 |
| 403 | 매출 데이터가 없어 컨텍스트 구성 불가 |
| 504 | 응답 생성 시간 초과 |
| 500 | 답변 생성 실패 |

---
### 📌 (4) 메뉴 사진 인식 — `POST /internal/ai/menu-recognition` (v2) 

📥 **입력**: `storeId`(필수), `image`(필수, 메뉴판 이미지)

📤 **출력**: `detectedItems` 배열 (이름 / 가격 / 신뢰도)

⚠️ **에러**: 400(지원하지 않는 형식), 422(인식 실패)


### 📌 (5) 리뷰 요약 배치 — `POST /internal/ai/reviews/summarize` (v3)

📥 **입력**: `storeId`(필수), `reviews`(필수, 크롤링된 리뷰 원문 배열)

📤 **출력**: `sentimentSummary`, `keyPhrases`

⚠️ **에러**: 422(분석할 리뷰 없음)

리뷰 수집 시점에 1회만 호출해 요약을 저장하고, 챗봇·솔루션 생성은 저장된 요약만 참조한다(요청마다 원문을 주입하면 입력 토큰이 폭증하므로 배치화).

---

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할

```
[FE] ── 매출 업로드(UP-01) ──▶ [BE] ──① forecast/batch──▶ [AI 예측 모듈]
                                 │                          └─ 그 달 일별 예측 → SALES_PREDICTION 저장
                                 │
                                 └──② solutions/generate──▶ [AI 솔루션 모듈]
                                                              └─ 카드 3장 + 인사이트 → SOLUTION_BUNDLE 저장

[BE 스케줄러] ── 매일 00:00 ──▶ ② solutions/generate 만 재호출 (①은 재호출 없음)

[FE] ── 챗봇 질문(SOL-05) ──▶ [BE] ──▶ [AI 챗봇 에이전트] ──툴 호출──▶ [BE 분석 모듈 6종]
```

- **예측과 솔루션의 분리**: 매출 원본은 월 중에 바뀌지 않으므로 예측은 업로드 시 1회 배치로 확정하고 이후 조회만 한다. 매일 바뀌는 건 날짜·요일(및 v2의 날씨·공휴일)이므로 솔루션 생성만 매일 다시 돈다.
- **계산과 생성의 분리**: 매출분석 화면의 KPI·추이·상품 랭킹은 AI를 거치지 않고 BE 분석 모듈이 DB에서 직접 집계한다. AI가 실제로 만드는 값은 예측 수치·솔루션 카드·AI 인사이트로 한정되며, 이 경계 덕분에 "이 숫자가 어디서 나왔는가"가 항상 명확하다.
- **로직 단일화**: 챗봇 툴과 매출분석 화면이 같은 분석 모듈 API를 쓰므로 화면 수치와 챗봇 답변 수치가 구조적으로 일치한다.

### 호출 흐름 (시퀀스 다이어그램)

```mermaid
sequenceDiagram
    participant FE as 프론트엔드
    participant BE as 백엔드(BE)
    participant AI as AI 서버
    participant DB as DB

    FE->>BE: 매출 업로드(UP-01)
    BE->>AI: POST /internal/ai/forecast/batch
    AI-->>BE: 200 OK (predictions: 일별 배열)
    BE->>DB: SALES_PREDICTION 저장

    BE->>AI: POST /internal/ai/solutions/generate (triggerType=UPLOAD)
    AI-->>BE: 200 OK (solutionCards, aiInsight)
    BE->>DB: SOLUTION_BUNDLE 저장

    Note over BE,AI: 매일 00:00 — solutions/generate만 재호출(SCHEDULED)

    FE->>BE: GET /solutions/today
    BE-->>FE: 솔루션 카드 + AI 인사이트 반환
```

---

## 4. API 호출 예시와 응답
<details>
<summary><strong>✅ 예시1. 매출 예측 배치</strong></summary>

```bash
curl -X POST https://ai-internal.internal/internal/ai/forecast/batch \
  -H "X-Internal-Api-Key: {서버간 인증키}" \
  -H "Content-Type: application/json" \
  -d '{
    "storeId": 1024,
    "uploadId": 583,
    "targetMonth": "2026-08",
    "salesRecords": [ { "orderDatetime": "2026-08-01T12:03:00+09:00", "menuName": "아메리카노", "quantity": 2, "amount": 9000 } ]
  }'
```
```json
{
  "status": "SUCCESS",
  "predictions": [ { "date": "2026-08-01", "predictedAmount": 380000 } ],
  "modelVersion": "ridge_v1"
}
```
</details>

<details>
<summary><strong>✅ 예시2. 솔루션 생성</strong></summary>

```bash
curl -X POST https://ai-internal.internal/internal/ai/solutions/generate \
  -H "X-Internal-Api-Key: {서버간 인증키}" \
  -H "Content-Type: application/json" \
  -d '{
    "storeId": 1024,
    "targetDate": "2026-08-31",
    "triggerType": "SCHEDULED",
    "metrics": { "salesSummary": { "netSales": 11836000, "vsPrevPeriod": -0.12 }, "predictedSalesToday": 410000 }
  }'
```
```json
{
  "status": "SUCCESS",
  "targetDate": "2026-08-31",
  "solutionCards": [ { "rank": 1, "title": "평일 14~17시 프로모션 진행", "evidence": { "metric": "hourly_contribution", "period": "14-17", "value": 30000 }, "detailContent": "..." } ],
  "aiInsight": "이번 달 매출은 지난달 대비 12% 감소했습니다."
}
```
</details>
<details>
<summary><strong>✅ 예시3. 챗봇 답변</strong></summary>

```bash
curl -X POST https://ai-internal.internal/internal/ai/chat/messages \
  -H "X-Internal-Api-Key: {서버간 인증키}" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "storeId": 1024,
    "question": "오늘 솔루션 왜 이렇게 나왔어?",
    "context": "오늘 생성된 솔루션 상세보기 전체 내용"
  }'
```
```
data: {"answerChunk":"오늘 솔루션은 오후 14~17시 매출이","evidence":null}
data: {"answerChunk":" 다른 시간대보다 낮아서 나온 거예요.","evidence":{"metric":"hourly_contribution","period":"14-17","value":30000}}
data: [DONE]
```
</details>


> 위 예시는 현재 설계된 계약(스펙)이다. 실제 응답값은 예측모델 스텁 서버 구현 후 테스트해 캡처할 예정이며, 확정되는 대로 이 문서에 실제 테스트 결과로 갱신한다.

---

## 5. 확인이 필요한 사항

- 예측 모델 최종 선정(Ridge / Prophet / LightGBM, 데이터 부족 시 선형회귀) — 정확도·학습/추론 비용 비교 후 결정
- `forecast/batch` 실패 시 재시도 정책 (실패하면 그 달 전체 예측이 없는 상태가 되므로 영향이 큼)
- 서버간 인증 방식 (API Key vs mTLS) 최종 확정

# 모델 추론 성능 최적화

> 선행 문서: [[모델 API 설계]] · 후속 문서: [[서비스 아키텍처 모듈화]]

맴매는 점주가 **월 1회** POS 매출 파일을 직접 올리는 서비스다. 매출 원본이 월 중에 바뀌지 않는데도 화면을 열 때마다 예측을 다시 돌리거나 솔루션을 다시 생성하면, 점주는 매번 수 초를 기다리고 같은 날 재진입 시 내용까지 달라진다. 반대로 무엇을 언제 계산할지 정해두면 점주가 보는 화면은 DB 조회만으로 끝난다.

또한 1단계에서 AI API를 **동기 호출**로 설계했기 때문에, 요청 전 구간이 타임아웃 안에 끝나야 한다는 제약이 생겼다. 이 문서는 그 제약 아래에서 지연이 어디서 발생하는지 분석하고, 우리 서비스의 트래픽 패턴에 맞는 최적화 계획을 정리한 것이다.

## 0. 우리 서비스의 트래픽 특성

| 항목 | 특성 |
| --- | --- |
| 데이터 유입 | 월 1회 (POS 연동 불가, 점주가 엑셀 직접 업로드) |
| 사용 패턴 | 마감 후 하루 1~2회 진입, 상시 접속 아님 |
| 동시성 | 소수 사용자 × 무거운 단건 요청 (고 QPS 아님) |
| 갱신 주기 | 예측 = 업로드 시 1회 / 솔루션 = 업로드 직후 + 매일 00:00 |
| 호출 방식 | 전 엔드포인트 동기 (1단계 설계) |
| 데이터 규모 | 토스 POS 카페 176일(2025-12-08 ~ 2026-06-04), 결제 17,125건 |

> **전제: 우리 서비스에는 실시간 추론 요구가 없다.**
> 대신 동기 호출이므로 각 요청이 타임아웃 안에 끝나야 한다. 이 두 가지가 아래 모든 결정의 근거다.

---

## 1. 기존 모델 추론의 성능 지표

### 1.1 측정 조건

동일 하드웨어, 토스 POS 카페 데이터(176일, 결제 17,125건), 동일 요청 시퀀스, warm-up 10회 후 100회 반복, p50/p95/p99 기록. 도구는 `locust`(부하), `psutil`(자원).

### 1.2 모델 학습·추론 비용 (실측 완료)

rolling origin 66회 평가 기준, 학습과 예측을 모두 포함한 총 소요 시간이다.

| 모델 | 66 origin 총 소요 | 회당 환산 |
| --- | --- | --- |
| Seasonal Naive | 0.12s | 약 2ms |
| **Ridge (선정)** | **0.94s** | **약 14ms** |
| LightGBM | 1.33s | 약 20ms |
| Prophet | 23.51s | 약 356ms |

> **모델 추론이 병목이 아님이 실측으로 확인되었다.** 선정 모델(Ridge)의 회당 학습+예측 비용이 약 14ms로, 요청 전체 시간에서 차지하는 비중이 무시할 수준이다. 따라서 모델 경량화·하드웨어 가속 계열 최적화는 적용 대상이 없다.

### 1.3 API 레벨 지표 (측정 예정)

| 대상 | 측정 항목 | Before |
| --- | --- | --- |
| `forecast/batch` | 총 처리시간, 구간별 분해 | 측정 예정 |
| `solutions/generate` | 총 처리시간, 입력 토큰 수 | 측정 예정 |
| `chat/messages` | TTFB, 총 생성시간, 입력 토큰 수 | 측정 예정 |
| AI → BE 툴 6종 | 개별 p95 | 측정 예정 |
| 공통 | 피크 메모리(RSS), CPU 사용률 | 측정 예정 |

> 최적화 전 버전을 별도 브랜치로 유지해 동일 조건에서 두 번 측정한다.
> `forecast/batch` 전 구간 실측 결과는 동기 호출 유지 여부의 판단 근거로도 사용한다.

---

## 2. 식별된 성능 병목 요소와 그 원인

1단계에서 정의한 엔드포인트를 성격에 따라 두 경로로 나눠 분석했다.

| 경로 | 해당 엔드포인트 | 지연의 성격 |
| --- | --- | --- |
| A. 자체 모델 | `forecast/batch` | 데이터 전달·전처리가 지배 |
| B. LLM 호출 | `solutions/generate`, `chat/messages`, `reviews/summarize`, `menu-recognition` | 외부 API 지연이 지배 |

### 2.1 경로 A — 매출 예측 (`forecast/batch`)

| 구간 | 비중 | 원인 |
| --- | --- | --- |
| 요청 body 파싱 (`salesRecords` 월간 전량) | **높음** | 수천~수만 건 JSON 역직렬화 및 전송 |
| 피처 생성 (집계, 전월 통계, 달력 피처) | **높음** | pandas 연산이 요청마다 반복 |
| 모델 학습 + 30일 예측 | **매우 낮음** | 실측 약 14ms (1.2절) |

> **원인 분석: 모델 추론 자체는 병목이 아니다.**
> 학습 데이터가 176행 규모라 선정 모델의 학습·추론이 14ms에 끝난다. 실제 지연은 월간 거래 전량을 HTTP body로 주고받는 구간과, 그 데이터를 매번 다시 집계하는 구간에서 발생한다.
> 따라서 **모델을 줄이는 최적화가 아니라 데이터 흐름을 줄이는 최적화**가 필요하다. 동기 호출이라 이 구간이 곧 504 위험 구간이기도 하다.

### 2.2 경로 B — LLM (`solutions/generate`, `chat/messages`)

| 구간 | 비중 | 원인 |
| --- | --- | --- |
| 외부 API TTFT | **지배적** | 1~3초 |
| 출력 토큰 생성 | 지배적 | 답변 최대 1,000토큰 |
| 입력 프롬프트 크기 | 중간 | 원본 데이터 주입 시 토큰 폭증 |
| 에이전트 툴 호출 왕복 | 중간 | 툴 지연이 사이클마다 누적 |
| 동일 조건 반복 호출 | 낭비 | 같은 날·같은 매장은 결과가 동일 |

> **원인 분석: 우리가 통제할 수 있는 변수는 네 개뿐이다.**
> 모델 생성 속도 자체는 외부 API에 달려 있으므로, **호출 시점 · 입력 토큰 수 · 캐싱 · 체감 지연**만이 설계로 개선 가능한 영역이다.

---

## 3. 적용할 최적화 기법의 구체적 계획

### 3.1 사전 연산 + 배치 예측 (최우선)

`forecast/batch`는 업로드 시 **1회만** 호출하고, 그 달 일별 예측 전량을 `SALES_PREDICTION`에 적재한다. 이후 모든 조회는 `/internal/v1/forecast` DB read로 처리하며, 매일 00:00 스케줄러는 `solutions/generate`만 재호출한다.

**왜 우리 서비스에 효과적인가** · 매출 원본이 월 중에 바뀌지 않으므로 예측값도 변하지 않는다. 요청 시점 재계산은 같은 답을 다시 구하는 낭비이며, 온라인 추론 서버 자체가 불필요해져 인프라 비용도 제거된다. 점주가 화면에서 보는 예측은 항상 DB 조회 한 번이다.

### 3.2 예측 시점 기준 피처 설계 — 오차 누적 차단

월초에 확정 가능한 정보만 피처로 사용한다.

```
사용    : dow, is_weekend, day_of_month, is_holiday,
          prev_month_mean, prev_month_dow_mean
미사용  : lag_1, lag_7 (예측 대상 월 내부의 과거값)
```

**왜 우리 서비스에 효과적인가** · 월 1회 업로드 구조에서는 30일치를 한 번에 뽑아야 한다. 자기 예측값을 다음 스텝 입력으로 되먹이면(recursive) 오차가 누적되어 후반 예측이 무의미해진다.

**실측 검증** · horizon이 30배 늘어도 정확도가 유지되는 것을 확인했다.

| 모델 | MAPE D+1 | MAPE D+7 | MAPE D+30 |
| --- | --- | --- | --- |
| Ridge | 15.26 | 15.58 | **15.48** |
| Prophet | 15.39 | 14.76 | **15.12** |

일반적인 recursive 시계열 예측은 horizon이 길어질수록 오차가 급증하지만, direct 방식을 채택한 결과 D+30이 D+1과 거의 동일한 수준을 유지했다. **"월초에 30일치를 일괄 생성한다"는 배치 구조의 타당성이 실측으로 뒷받침된다.**

### 3.3 집계 테이블 사전 구축

원시 거래 → `daily_sales_agg` + `hourly_profile`. 파싱·집계는 업로드 시 1회만 수행한다.

**왜 우리 서비스에 효과적인가** · 대시보드·예측·챗봇 툴 6종이 모두 같은 테이블을 재사용하므로 집계 연산이 한 번으로 줄어든다. 동기 호출에서 이 구간을 없애는 것이 타임아웃 회피의 핵심이다.

**영업일 기준 검토** · 24시간 영업 특성상 심야 수요가 자정 경계에서 분할되는 문제를 확인했다. 05:00 기준 재집계 시 요일별 일평균 매출이 금요일 +48,107원, 일요일 -61,199원 이동하며(나머지 요일은 ±8천원 이내), 방향은 예상과 일치했다.

다만 이동폭이 일평균 대비 3~4% 수준으로 모델 오차(MAPE 15%대) 범위 안에 묻힌다. 또한 POS 원본은 자정 기준이므로, 점주가 POS 화면과 대조할 때 수치가 어긋나는 비용이 더 크다. **따라서 `calendar_date`(자정) 단일 기준으로 통일한다.** 두 기준의 MAPE 비교 결과를 근거로 최종 확정한다.

> 05:00을 후보로 검토한 근거: 대상 매장 데이터에서 05~07시 거래가 176일간 0건으로, 어디를 잘라도 데이터 손실이 없는 구간이었다.

### 3.4 솔루션 배치 생성 (일 1회, LLM 1회 호출)

`solutions/generate`는 카드 3장과 AI 인사이트를 **LLM 1회 호출로 동시 생성**한다. `triggerType`이 `UPLOAD`든 `SCHEDULED`든 호출 횟수는 1회다.

**왜 우리 서비스에 효과적인가** · 화면 정의상 솔루션은 하루 단위로 고정된다(00:00 만료). 진입 시 생성하면 매 진입마다 수 초를 대기해야 하고, 같은 날 재진입 시 내용이 달라져 "어제는 늘리라더니 오늘은 줄이라"는 일관성 문제가 생긴다. 카드별 개별 호출(3회) 대신 1회로 묶으면 지연·비용이 1/3이 되고, 한 번에 생성하므로 카드 간 조언 중복도 방지된다.

### 3.5 계산과 생성의 분리

`solutions/generate` 입력은 원본 거래가 아니라 **BE 분석 모듈이 산출한 확정 지표(`metrics`)만** 전달한다. 프롬프트에 "제공된 수치만 사용, 직접 계산 금지"를 명시한다.

```json
{
  "metrics": {
    "salesSummary": { "netSales": 11836000, "vsPrevPeriod": -0.12 },
    "predictedSalesToday": 410000,
    "hourlyProfile": [{ "hour": 14, "amount": 30000 }],
    "categoryBreakdown": [{ "name": "커피", "share": 0.62 }]
  }
}
```

**왜 우리 서비스에 효과적인가** · 입력 토큰이 대폭 감소하고, 모델이 수치를 만들어낼 여지가 사라진다. 화면설계서의 "답변 수치가 산출값과 불일치 시 재생성" 예외 처리를 **구조적으로 불필요하게 만든다.** 재생성 방식은 지연을 2배로 만들고 종료 조건이 불명확해 채택하지 않는다.

응답의 `evidence` 필드가 이 원칙의 산물이다. 카드마다 근거 지표를 명시해 "이 숫자가 어디서 나왔는가"를 항상 추적할 수 있다.

### 3.6 Prompt Caching (`chat/messages`)

시스템 프롬프트와 매장 고정 컨텍스트(업종, 영업시간, 고정비 구조, 툴 스키마)를 `cache_control`로 캐싱한다.

**왜 우리 서비스에 효과적인가** · 이 구간은 같은 매장의 모든 질문에서 동일하다. `history`가 이어지는 구조이므로 질문이 2회 이상 발생하면 재전송이 곧 낭비이며, 캐시 히트 시 해당 구간의 입력 토큰 비용이 크게 절감되고 TTFT가 단축된다. 실제 히트율은 출시 후 로그로 측정해 TTL을 재조정한다.

### 3.7 리뷰 요약 배치화

`reviews/summarize`는 리뷰 수집 시점에 1회만 호출해 결과를 저장하고, 챗봇·솔루션은 저장된 요약(`/internal/v1/reviews/summary`)만 참조한다.

**왜 우리 서비스에 효과적인가** · 리뷰 수백 건을 요청 시점에 주입하면 입력 토큰이 폭증하고 TTFT가 악화된다. 리뷰는 갱신 빈도가 낮아 배치화에 따른 신선도 손실이 거의 없다.

### 3.8 SSE 스트리밍 (`chat/messages`)

챗봇 답변을 청크 단위로 스트리밍한다.

**왜 우리 서비스에 효과적인가** · 총 생성 시간은 줄지 않지만 **체감 지연(TTFB)**을 크게 낮춘다. 답변이 최대 1,000토큰으로 길어 효과가 크다. 명세에 504가 정의되어 있는데, 스트리밍이면 이미 전송된 부분은 화면에 남으므로 완전 실패가 아닌 부분 성공으로 처리된다.

### 3.9 에이전트 툴의 응답 시간 상한

AI → BE 툴 6종은 전부 사전 집계 테이블 조회로 구현하며, 목표는 **개별 50ms 이내**다.

**왜 우리 서비스에 효과적인가** · 에이전트가 툴을 여러 번 호출하는 사이클 구조라 툴 지연이 누적된다. 툴 하나가 500ms면 4회 호출 시 2초가 LLM 생성 시간과 별도로 추가되어 타임아웃 여유가 사라진다. 툴이 사전 집계 테이블만 읽으면 이 구간을 상수 시간으로 억제할 수 있다.

### 3.10 단일 에이전트 그래프 (LangGraph)

`chat/messages`는 LangGraph 기반 단일 에이전트로 구성한다. 그래프는 `agent`(모델 호출) ↔ `tools`(툴 실행) 두 노드의 조건부 사이클이며, 멀티 에이전트로 분리하지 않는다.

**왜 우리 서비스에 효과적인가** · 점주의 질문은 "이번 달 왜 떨어졌어?" 같은 단발성이고, 툴 3~4개를 순차 호출하면 답이 나온다. 서브 에이전트로 나누면 LLM 호출이 2~3배로 늘어 동기 응답 시간이 그만큼 늘고, 답이 이상할 때 어느 에이전트 탓인지 추적할 수 없다. LangGraph를 채택한 이유는 그래프 분기가 필요해서가 아니라, 툴 실패 시 폴백 처리와 스텝별 토큰·지연 관측이 표준화되어 위 성능 측정에 그대로 활용되기 때문이다.

---

## 4. 명시적으로 배제한 최적화 기법

일반적으로 권장되는 기법 중 우리 서비스에는 맞지 않아 제외한 것들이다. 무엇을 하지 않을지 정하는 것도 설계의 일부다.

| 기법 | 배제 사유 |
| --- | --- |
| Quantization / Knowledge Distillation | 선정 모델(Ridge)의 학습+추론이 실측 14ms. 압축할 대상이 없다 |
| CUDA / TensorRT 하드웨어 가속 | GPU 가속 대상 연산이 존재하지 않는다. GPU 인스턴스 비용만 추가된다 |
| 동적 배칭 (vLLM 등) | 자체 LLM 서빙이 없다(외부 API 사용). 예측은 이미 월 1회 배치다 |
| 별도 요약 모델 서빙 (KoBART 등) | 요약은 리뷰 수집 시 배치로 충분하다. 전용 모델 서빙 시 인프라·운영 부담 대비 품질 이득이 없어 기존 LLM API로 처리한다 |
| 대화 이력 LLM 요약 압축 | 압축을 위해 LLM을 1회 더 호출하면 해당 턴 지연이 2배가 된다. `history` 최근 N개 절단으로 충분하다 |
| 멀티 에이전트 분리 | 3.10 참조. 동기 응답 구조에서 호출 횟수 증가는 곧 타임아웃 위험이다 |
| Transformer / LSTM 계열 예측 모델 | 학습 샘플 176행. 수천 스텝을 전제하는 아키텍처로는 수렴하지 않는다 |

---

## 5. 최적화 적용 후의 기대 성능 지표

| 지표 | Before | After (목표) | 산정 근거 |
| --- | --- | --- | --- |
| 예측 조회 p95 | 측정 예정 | < 50 ms | 요청 시 추론 → 인덱스 조회로 대체 |
| 솔루션 조회 p95 | 측정 예정 | < 50 ms | 진입 시 생성 → 배치 결과 조회로 대체 |
| 분석 API p95 (툴 6종) | 측정 예정 | < 200 ms | 원본 재집계 → 집계 테이블 조회 |
| `chat/messages` TTFB | 측정 예정 | < 1.0 s | SSE 스트리밍 + 프롬프트 캐싱 |
| `chat/messages` 입력 토큰 | 측정 예정 | 70% 이상 감소 | 원본 표 → 확정 지표 JSON 주입 |
| `forecast/batch` 총 처리시간 | 측정 예정 | 타임아웃 내 안정 | 모델 14ms 확정, 전처리 최적화가 관건 |
| 처리량 (RPS) | 측정 예정 | 3배 이상 | 요청 경로에서 모델 추론 제거 |

> After 목표치는 근거를 함께 명시한 값이며, 실측 후 달성/미달을 판정하고 미달 시 원인과 후속 조치를 이 문서에 추가한다.

---

## 6. 모델 선정 실험 결과

### 6.1 실험 설계

```
검증 : rolling origin (origin 하루씩 이동, expanding window)
       origin 범위 2026-03-01 ~ 2026-05-05 (66회)
       각 origin에서 이전 데이터로 학습 → 이후 30일 예측
지표 : MAPE(주) / MAE(보조), horizon별 분리 집계
피처 : 전 모델 공통 셋 사용 (Prophet 제외 — 날짜만 입력받는 구조)
```

데이터 규모(176일)상 독립적인 검증 분할을 충분히 확보할 수 없어 rolling origin 방식을 택했다. 평가 구간이 서로 중첩되므로 완전 독립 시행은 아니나, 단일 분할 대비 훨씬 안정적인 오차 추정치를 얻을 수 있다.

### 6.2 최종 결과

| 모델 | MAPE D+1 | MAPE D+7 | MAPE D+30 | MAE | 소요시간(66회) |
| --- | --- | --- | --- | --- | --- |
| Seasonal Naive (베이스라인) | 21.37 | 20.02 | 18.62 | 209,155 | 0.12s |
| **Ridge (피처 6종) — 선정** | **15.26** | 15.58 | 15.48 | **192,589** | **0.94s** |
| Prophet | 15.39 | **14.76** | **15.12** | 194,215 | 23.51s |
| LightGBM | 21.34 | 20.52 | 20.49 | 224,918 | 1.33s |

### 6.3 선정 근거 — Ridge

Ridge와 Prophet의 정확도 차이는 D+30 MAPE 0.36%p, MAE 1,626원으로, 평가 구간이 중첩됨을 고려하면 유의한 격차로 보기 어렵다. 따라서 정확도가 아닌 **운영 요건**으로 선정했다.

1. **추론 비용** — Ridge 0.94초 vs Prophet 23.51초(회당 14ms vs 356ms). `forecast/batch`가 동기 호출로 설계되어 있어, 매장 수 증가 시 Prophet의 재학습 비용이 그대로 타임아웃 위험으로 직결된다.
2. **피처 통제** — 향후 날씨·프로모션 등 외생변수를 추가할 때 Ridge는 피처 열 추가로 대응 가능하나, Prophet은 `add_regressor`를 거쳐야 한다.
3. **설명 가능성** — Ridge 계수는 요일별 효과로 직접 해석되어, 솔루션 카드의 `evidence` 근거로 재사용할 수 있다.
4. **의존성** — Prophet은 Stan 백엔드가 필요해 컨테이너 이미지와 빌드 시간이 늘어난다.

> Prophet은 D+7·D+30에서 근소하게 우수하므로, 데이터가 1년 이상 축적되어 연간 계절성 학습이 가능해지면 재평가한다.

**LightGBM 탈락** — 베이스라인(18.62%)조차 이기지 못했다(20.49%). 학습 샘플 176행 규모에서는 트리 모델의 표현력이 과적합으로 이어져 일반화 성능이 확보되지 않는다. 데이터 규모에 맞는 모델을 선택해야 한다는 사례로 기록한다.

### 6.4 피처 선정 과정

최종 피처 6종: `dow`, `is_weekend`, `day_of_month`, `is_holiday`, `prev_month_mean`, `prev_month_dow_mean`

| 피처셋 | n | MAPE D+30 | MAE |
| --- | --- | --- | --- |
| 전체 8종 | 8 | 16.04 | 197,658 |
| VIF 정리 | 5 | 15.64 | 194,488 |
| **최종 선정** | **6** | **15.48** | **192,589** |
| 전월 집계 제외 | 4 | 16.87 | 189,861 |
| 요일 관련만 | 2 | 19.67 | 215,662 |

**진단 지표만으로 판단하지 않았다.** 상반된 사례가 두 건 있었다.

- `is_weekend`는 VIF 7.51로 `dow`(3.29)와 중복이 의심되었으나, permutation importance에서 가장 큰 기여도(0.188)를 보였고 실제 포함 시 D+30 MAPE가 15.64% → 15.48%로 개선되었다. 원핫 인코딩된 `dow`는 규제가 7개 열에 분산되는 반면, `is_weekend`는 단일 변수로 주말 효과(평일 대비 1.9배)를 집약 학습하기 때문이다.
- 반대로 전월 집계 2종은 permutation importance가 음수(-0.0003, -0.0005)로 무의미해 보였으나, 제외 시 D+30 MAPE가 15.48% → 16.87%로 1.4%p 악화되었다. permutation importance는 단일 test 구간 기준이라 표본이 작았던 반면 rolling origin은 66회 반복이므로, 후자를 신뢰했다.

`month`는 기여도가 0으로 측정되었고, 학습 구간(12~5월)에 없는 월을 예측할 때 외삽 위험이 있어 제외했다. `week_of_month`는 `day_of_month`와 VIF 20을 넘는 중복(파생 관계)으로 제외했다.

**인코딩 옵션** · 원핫 인코딩에 `drop='first'`를 적용하면 D+30 MAPE가 16.04% → 16.58%로 악화되었다. 기준 범주만 절편에 흡수되어 나머지 범주에 규제가 비대칭적으로 걸리기 때문이며, Ridge의 L2 규제가 완전공선성을 이미 처리하므로 전체 범주를 유지했다.

> 선정 모델명은 `forecast/batch` 응답의 `modelVersion`(`ridge_v1`)에 반영된다.

---

## 7. 미확정 항목

- [ ] API 레벨 Before 수치 실측 (1.3절)
- [ ] `forecast/batch` 전 구간 실측 후 동기 호출 유지 여부 최종 확인
- [ ] `calendar_date` 단일 기준 확정 (05:00 cutoff와 MAPE 비교)
- [ ] 요일별 오차 분해 → 주말 전용 피처 추가 여부 검토
- [ ] 날씨 데이터 연동 시점 및 방식 (예측 피처 vs 당일 보정 계수)

# 서비스 아키텍처 모듈화

> 선행 문서: [[모델 추론 성능 최적화]]

맴매는 AI 파트와 백엔드 파트가 나뉘어 개발되며, AI 쪽은 예측 모델을 4종 비교해 선정하는 중이고 LLM 프롬프트도 계속 바뀐다. 모델 로직이 서비스 코드에 섞여 있으면 모델 하나 바꿀 때마다 전체를 다시 배포해야 하고, 실험 중인 모델 때문에 대시보드가 멈출 수 있다.

또 하나 중요한 제약이 있다. 솔루션·챗봇은 외부 LLM API에 의존하는데, **그쪽이 죽어도 매출 분석은 살아 있어야 한다.** 점주 입장에서 조언은 없어도 되지만 매출 숫자는 봐야 하기 때문이다.

이 문서는 위 두 가지를 기준으로 모듈 경계를 나눈 결과다.

## 1. 모듈화 적용 후 서비스 아키텍처

```mermaid
flowchart TB
    subgraph Client["클라이언트"]
        FE["웹 프론트엔드<br/>매출분석 · 솔루션 · 챗 UI"]
    end

    subgraph Backend["백엔드 (BE)"]
        GW["API Gateway / BFF<br/>인증 · 라우팅"]
        ING["데이터 수집 모듈<br/>POS 업로드 · 검증 · 정규화"]
        ANL["분석 모듈<br/>매출집계 · 고정비 · 순익<br/>툴 API 6종 제공"]
        SCH["스케줄러<br/>매일 00:00"]
    end

    subgraph AI["AI 서버 (독립 배포)"]
        PRED["예측 모듈<br/>forecast/batch"]
        SOL["솔루션 모듈<br/>solutions/generate<br/>chat/messages"]
        AUX["보조 모듈<br/>menu-recognition (v2)<br/>reviews/summarize (v3)"]
    end

    subgraph Data["데이터 계층"]
        RAW[("원장 DB<br/>거래 원본")]
        AGG[("집계 테이블<br/>daily_sales_agg<br/>hourly_profile")]
        PREDDB[("SALES_PREDICTION")]
        SOLDB[("SOLUTION_BUNDLE<br/>saved_solution")]
        REG[("모델 레지스트리")]
        CACHE[("Redis<br/>prompt 캐시")]
    end

    FE --> GW
    GW --> ING & ANL
    GW -->|SSE| SOL
    ING -->|"파서 어댑터<br/>Toss / OKPOS"| RAW
    RAW -->|"ETL · 이중 날짜 기준"| AGG
    ANL --> AGG
    GW -->|"업로드 시 1회"| PRED
    GW -->|"업로드 직후"| SOL
    SCH -->|"매일 00:00"| SOL
    PRED --> PREDDB
    PRED --> REG
    SOL --> SOLDB
    SOL -->|"툴 호출 6종"| ANL
    SOL <--> CACHE
    ANL --> PREDDB
```

---

## 2. 각 모듈의 책임과 분리 근거

| 모듈 | 책임 (domain) | 왜 이 경계로 분리했는가 |
| --- | --- | --- |
| **데이터 수집 모듈** (BE) | POS 파일 업로드·검증, 이중 날짜 기준(calendar/business) 산출, 취소 건 소급 처리, 카테고리 정규화 | POS 벤더별 포맷이 계속 추가된다(토스 → OK POS → 기타). **어댑터 패턴**으로 파서만 교체 가능하도록 격리해, 신규 POS 지원 시 다른 모듈은 무변경이다 |
| **분석 모듈** (BE) | 매출 집계, 고정비 반영 순익, 시간대별 기여이익, AI → BE 툴 6종 제공 | 결정론적 계산 영역이다. 회계 로직은 정확성이 생명이므로 확률적 생성과 물리적으로 분리한다. **매출분석 화면과 챗봇 툴이 이 모듈을 공유**해 로직 중복을 제거한다 |
| **예측 모듈** (AI) | 피처 생성, 모델 학습·추론, 월간 배치 예측 | 모델 교체·재학습 주기가 서비스 배포 주기와 다르다. 현재 4종을 비교 중이라 교체가 잦은데, 모델 롤백이 서비스 롤백을 유발해서는 안 된다. Python ML 스택 의존성도 BE에서 격리된다 |
| **솔루션 모듈** (AI) | 프롬프트 조립, LLM 호출, LangGraph 에이전트 오케스트레이션, SSE 스트리밍 | **외부 API 의존 = 장애 격리 대상.** LLM API 장애 시에도 매출분석은 정상 동작해야 한다. 지연 특성(초 단위)이 달라 스케일링 단위도 별도여야 한다 |
| **보조 모듈** (AI) | 메뉴 사진 인식(v2), 리뷰 감성 요약(v3) | 후속 버전 기능이라 v1 배포와 생명주기가 다르다. 같은 AI 서버 안에 두되 라우트를 분리해 v1 안정성에 영향을 주지 않는다 |

### 2.1 에이전트 구조 (솔루션 모듈 내부)

LangGraph 기반 단일 에이전트. `agent` ↔ `tools` 두 노드의 조건부 사이클로 구성한다.

```mermaid
flowchart LR
    START([질문 + context]) --> AG[agent<br/>LLM 호출]
    AG -->|tool_calls 있음| TL[tools<br/>BE 분석 모듈 조회]
    TL --> AG
    AG -->|tool_calls 없음| FIN([SSE 스트리밍 응답])
```

`context`(오늘의 솔루션 상세보기)만으로 답할 수 있으면 툴을 부르지 않고 바로 응답한다. 부족할 때만 툴 6종을 호출한다.

**설계 원칙**

- 툴은 6개 이하로 유지해 설명 중복에 따른 오선택을 방지한다.
- 계산은 코드가, 해석은 모델이 담당한다. 툴은 사전 집계 테이블 조회만 수행(목표 50ms 이내).
- 대화 이력은 LangGraph checkpointer가 아닌 **BE의 `chat_message` 테이블**에 저장한다. 그래프 실행 상태와 화면 표시용 메시지는 용도가 다르며, 소유권 검증·보관 기간 배치·감사 로그가 모두 메시지 테이블에 걸리기 때문이다. AI는 `history` 파라미터로 받기만 한다.
- 툴 실행 실패 시 `agent` 노드로 복귀해 재시도하며, 2회 실패 시 실패 문구를 반환한다.

---

## 3. 모듈 간 인터페이스 설계

### 3.1 통신 방식

| 구간 | 방식 | 비고 |
| --- | --- | --- |
| FE ↔ BE | REST / JSON | 챗봇만 SSE |
| BE → AI | REST / JSON, **동기** | 1단계 설계 |
| AI → BE (툴) | REST / JSON, 동기 | 내부 조회 전용 |
| 스케줄러 → AI | REST / JSON, 동기 | 매일 00:00 |

### 3.2 엔드포인트 계약

상세 스키마는 [[모델 API 설계]] 참조. 여기서는 모듈 간 경계만 정리한다.

**BE → AI**

| 엔드포인트 | 호출 시점 | 반환 |
| --- | --- | --- |
| `POST /internal/ai/forecast/batch` | 업로드 시 1회 | 그 달 일별 예측 배열 |
| `POST /internal/ai/solutions/generate` | 업로드 직후 + 매일 00:00 | 카드 3장 + AI 인사이트 |
| `POST /internal/ai/chat/messages` | 사용자 질문 시 | SSE 청크 스트림 |
| `POST /internal/ai/menu-recognition` (v2) | 메뉴 등록 시 | 인식 항목 배열 |
| `POST /internal/ai/reviews/summarize` (v3) | 리뷰 수집 시 | 감성 요약 |

**AI → BE (툴 6종)**

| 엔드포인트 | 반환 |
| --- | --- |
| `GET /internal/v1/sales/summary` | 기간 매출 요약·전기 대비 증감 |
| `GET /internal/v1/sales/categories` | 카테고리·상품별 기여도 |
| `GET /internal/v1/sales/hourly-profile` | 요일 × 시간 매출 분포 |
| `GET /internal/v1/forecast` | 저장된 일별 예측 |
| `GET /internal/v1/profit` | 고정비 반영 순이익 |
| `GET /internal/v1/reviews/summary` | 저장된 리뷰 감성 요약 |

### 3.3 데이터 포맷 규약

| 항목 | 규약 |
| --- | --- |
| 인코딩 | UTF-8 JSON |
| 금액 | 정수(원 단위), 소수점 없음 |
| 날짜 | `YYYY-MM-DD` / 일시는 ISO 8601 (`+09:00`) |
| 날짜 기준 | 화면용은 `calendar_date`, 모델용은 `business_date` — 응답에 어느 기준인지 명시 |
| 비율 | 소수(0.62), 퍼센트 아님 |
| 상태 | `status` 필드로 `SUCCESS` / 오류는 HTTP 상태코드 |

### 3.4 호환성 관리

| 항목 | 내용 |
| --- | --- |
| 버저닝 | URL 경로(`/v1`) + 응답에 `modelVersion`, `promptVersion` 포함 |
| 계약 관리 | OpenAPI 스펙을 레포에 커밋, 스펙 우선 개발. 변경은 PR 리뷰 |
| 하위 호환 | 필드 추가는 허용, 삭제·타입 변경은 버전 상향 |
| 저장 스냅샷 | `saved_solution`은 생성 시점의 `modelVersion`, `promptVersion`, `evidence`를 함께 저장해 사후 추적 가능 |
| 인증 | 서버 간 `X-Internal-Api-Key` (mTLS 전환 검토 중). LLM API 키는 AI 서버에만 보관하고 클라이언트에 노출하지 않는다 |
| 권한 | `storeId` 소유권을 BE에서 검증한 뒤 AI를 호출한다. AI는 전달받은 `storeId` 범위만 조회한다 |

---

## 4. 모듈화로 기대되는 효과

1. **모델 교체 시 영향 범위 0** — 4종 비교 후 어떤 모델이 선정되어도 `forecast/batch` 응답 스키마가 같으면 BE·FE 변경 없이 AI 서버만 재배포한다. 응답의 `modelVersion`으로 어느 모델이 쓰였는지만 구분한다.
2. **POS 포맷 추가 시 파서 1개** — OK POS(김밥집) 대응은 어댑터 클래스 추가로 끝나며 분석·예측 모듈은 무변경이다.
3. **장애 격리** — LLM API 장애 시 솔루션·챗봇만 degrade되고, 매출분석 화면과 예측 조회는 정상 동작한다. 점주가 숫자를 못 보는 상황은 발생하지 않는다.
4. **수치 일관성** — 챗봇 툴과 매출분석 화면이 동일한 분석 모듈 API를 사용하므로 화면과 챗봇의 수치가 구조적으로 일치한다. 별도 구현 시 필연적으로 발생하는 불일치가 원천 차단된다.
5. **병렬 개발** — API 계약 확정 후 AI 파트와 BE 파트가 동시에 진행한다. 스텁 서버로 통합 대기 없이 각자 개발·테스트가 가능하다.
6. **독립 스케일링** — 솔루션 모듈은 외부 API 대기가 길어 워커 수 증설이 유효하고, 예측 모듈은 월 1회 배치라 상시 자원이 거의 필요 없다. 한 서버에 묶여 있으면 이 차이를 반영할 수 없다.

---

## 5. 모듈화 설계가 우리 서비스 시나리오에 부합하는 근거

실제로 발생할 변경 요구를 기준으로 영향 범위를 점검했다.

| 변경 요구 | 영향 모듈 | 무변경 모듈 |
| --- | --- | --- |
| 예측 모델 교체 (Ridge → LightGBM) | AI 예측 모듈 | BE 전체 · FE · 솔루션 모듈 |
| 신규 POS(배달 플랫폼 등) 지원 | BE 데이터 수집 (파서 어댑터 1개) | 분석 · 예측 · 솔루션 · FE |
| 프롬프트 개선으로 솔루션 문구 변경 | AI 솔루션 모듈 | 분석 · 예측 · FE |
| 순익 계산식 변경 (야간 가산 인건비 추가) | BE 분석 모듈, 정보입력 화면 | 예측 · 솔루션 (툴 스키마 유지 시) |
| 솔루션 카드 3장 → 5장 | AI 솔루션 모듈 프롬프트, FE | 분석 · 예측 |
| 챗봇 툴 추가 (예: 경쟁점 비교) | BE 분석 모듈 + AI 툴 등록 | 예측 · FE |
| 메뉴 사진 인식(v2) 추가 | AI 보조 모듈, FE | v1 전체 |

**구체 사례 — 모델 교체 시나리오**

현재 4종을 비교 중이므로 이 변경은 실제로 발생한다. 모듈화 전이라면 예측 코드가 BE 안에 있어 모델을 바꿀 때마다 BE 전체를 재배포해야 하고, 실험용 모델의 의존성 충돌이 매출분석 API까지 멈출 수 있다.

모듈화 후에는 AI 서버 컨테이너만 교체하면 되고, `forecast/batch` 응답 스키마가 동일하므로 BE는 코드 한 줄도 바뀌지 않는다. 새 모델이 문제를 일으켜도 롤백 범위가 AI 서버 하나로 한정된다.

**구체 사례 — LLM API 장애 시나리오**

솔루션·챗봇이 실패해도 `SALES_PREDICTION`과 집계 테이블은 이미 DB에 있으므로, 점주는 매출분석 화면과 이번 달 예측을 정상적으로 볼 수 있다. 실패하는 것은 "오늘의 솔루션" 카드와 챗봇뿐이며, 화면설계서에 정의된 실패 문구로 처리된다. 모듈이 합쳐져 있었다면 LLM 타임아웃이 같은 프로세스의 조회 요청까지 지연시켰을 것이다.

---

## 6. 미확정 항목

- [ ] 서버 간 인증 방식 최종 확정 (API Key vs mTLS)
- [ ] `forecast/batch` 실패 시 재시도 정책 (BE 재시도 vs 사용자 재시도)
- [ ] `history` 절단 정책 — BE에서 자를지, 몇 턴으로 할지
- [ ] 대화 이력 보관 기간