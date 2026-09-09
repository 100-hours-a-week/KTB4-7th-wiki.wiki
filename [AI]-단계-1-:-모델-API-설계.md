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
  "history": [
    { "date": "2026-05-01", "amount": 1216650 },
    { "date": "2026-05-02", "amount": 1043870 },
    { "date": "2026-07-31", "amount": 1147101 }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| storeId | int | O | 매장 ID |
| uploadId | int | O | 이번 업로드 건 ID |
| targetMonth | string | O | 예측 대상 월 (history 이후의 달) |
| history | array | O | 누적 전체 일별 매출 시계열 |

📤 **출력 (200)**
```json
{
  "status": "SUCCESS",
  "targetMonth": "2026-08",
  "predictions": [
    { "date": "2026-08-01", "predictedAmount": 380000 },
    { "date": "2026-08-02", "predictedAmount": 405000 }
  ],
  "monthlyTotal": {
    "predictedAmount": 37200000, # 월간 예상 매출
    "vsPrevMonth": -0.05         # 전원 대비 증감 비율
  },
  "dowAverage": [
    { "dow": "MON", "predictedAmount": 1070000 },  # 요일 평균
    { "dow": "TUE", "predictedAmount": 1010000 },
    { "dow": "SAT", "predictedAmount": 1910000 }
  ],
  "modelVersion": "ridge_v1"
}
```
월 합계·요일별 평균은 일별보다 신뢰도가 높고 솔루션 카드에 그대로 쓰이므로 응답에 함께 담는다.
- `monthlyTotal` → "8월 예상 매출 3,720만원, 전월 대비 -5%" (점주 최대 관심 지표)
- `dowAverage` → "화요일이 가장 낮음" → 요일 타겟 프로모션 카드


### 매출 데이터 부족 시

| history 길간 | 동작 |
|---|---|
| 3개월 이상 | 정상 예측 |
| 3개월 미만 | 예측 불가, `status: INSUFFICIENT_HISTORY` + `daily: []` |


```json
{
  "status": "INSUFFICIENT_HISTORY",
  "targetMonth": "2026-08",
  "requiredMonths": 3,
  "providedMonths": 1,
  "predictions": []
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
  "salesAnalysisId": 771,
  "targetDate": "2026-08-31",
  "triggerType": "UPLOAD",

  "context": {
    "dayOfWeek": "MON",
    "isWeekend": false,
    "dataBasisPeriod": "2026-07"
  },

  "metrics": {
    "salesSummary": { "netSales": 11836000, "vsPrevPeriod": -0.12 },
    "predictedSalesToday": 410000,
    "hourlyProfile": [
      { "dayType": "WEEKDAY", "hour": 14, "amount": 30000 },
      { "dayType": "WEEKEND", "hour": 14, "amount": 92000 }
    ],   
    "categoryBreakdown": [
      { "name": "커피", "share": 0.62, "vsPrevPeriod": -0.12 }
    ]
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| storeId | int | O | 매장 ID |
| salesAnalysisId | int | O | 매출 분석 ID |
| targetDate | string | O | 솔루션 생성 대상 날짜 (YYYY-MM-DD) |
| triggerType | string | O | `UPLOAD`(업로드 직후 1회) / `SCHEDULED`(매일 00:00) |
| context | object | O | 오늘 맥락 |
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
      "evidence": { "metric": "hourly_contribution", "dayType": "WEEKDAY", "period": "14-17", "value": 30000 }
      "detailContent": "오후 비피크 시간대 방문 유도를 위해..."
    }
  ],
  "aiInsight": "이번 달 매출은 지난달 대비 12% 감소했습니다.",
  "modelVersion": "claude-sonnet-4-5",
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
    "history": [
      { "date": "2026-05-01", "amount": 1216650 },
      { "date": "2026-07-31", "amount": 1147101 }
    ]
  }'
```

```json
{
  "status": "SUCCESS",
  "targetMonth": "2026-08",
  "predictions": [ { "date": "2026-08-01", "predictedAmount": 1180000 } ],
  "monthlyTotal": { "predictedAmount": 37200000, "vsPrevMonth": -0.05 },
  "dowAverage": [ { "dow": "MON", "predictedAmount": 1070000 } ],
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
    "salesAnalysisId": 771,
    "targetDate": "2026-08-31",
    "triggerType": "SCHEDULED",
    "context": {
      "dayOfWeek": "MON",
      "isWeekend": false,
      "dataBasisPeriod": "2026-07"
    },
    "metrics": {
      "salesSummary": { "netSales": 11836000, "vsPrevPeriod": -0.12 },
      "predictedSalesToday": 410000,
      "hourlyProfile": [ { "dayType": "WEEKDAY", "hour": 14, "amount": 30000 } ],
      "categoryBreakdown": [ { "name": "커피", "share": 0.62, "vsPrevPeriod": -0.12 } ]
    }
  }'
```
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
```json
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
