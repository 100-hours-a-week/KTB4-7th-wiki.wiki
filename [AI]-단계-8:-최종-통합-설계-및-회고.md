# 8단계 — 최종 통합 설계 및 회고

> 범위: AI 트랙 1~6단계(모델 API 설계 / 추론 성능 최적화 / 서비스 아키텍처 모듈화 / 멀티스텝 파이프라인 / 데이터 컨텍스트 보강(RAG) / 표준화된 도구 통합(MCP)) 통합.
> **현재 시점(9/10) 기준 1차 배포 전(예정 10/2)이며, 1~6단계 모두 "설계 확정 + 오프라인 실험 검증" 단계다.** 아래 정량 지표는 전부 오프라인 실험·설계 검증 수치이며 실서비스 운영 지표가 아니다.

---

## 1. 최종 통합 서비스 아키텍처

```mermaid
flowchart TD
    FE["클라이언트(FE)<br/>매출분석 · 솔루션 · 챗봇 UI"]

    subgraph BE["Backend (EC2, 장애 격리)"]
        COLLECT["데이터 수집<br/>POS 파서 어댑터"]
        ANALYSIS["분석 모듈<br/>집계·순이익·시간대 분석"]
        SCHED["스케줄러<br/>매일 00:00"]
    end

    subgraph AI["AI Server (별도 EC2, Backend SG만 인바운드 허용)"]
        FORECAST["예측 모듈<br/>Ridge(alpha=12), 7피처"]
        SOLUTION["솔루션 모듈<br/>Claude API, 카드 3장+인사이트"]
        CHAT["챗봇 에이전트<br/>LangGraph 단일 에이전트, 툴 6종"]
    end

    DB[("RDS MySQL<br/>SALES_PREDICTION · SOLUTION_BUNDLE · daily_sales_agg")]
    EXT["외부 API<br/>Claude API / 기상청·상권(v2)"]

    FE -->|"매출 업로드"| COLLECT
    COLLECT --> ANALYSIS
    ANALYSIS -->|"forecast/batch (업로드 1회)"| FORECAST
    FORECAST --> DB
    ANALYSIS -->|"solutions/generate 
    (업로드직후+00:00)"| SOLUTION
    SCHED --> ANALYSIS
    SOLUTION --> DB
    SOLUTION -->|"REST"| EXT

    FE -->|"챗봇 질문"| CHAT
    CHAT -->|"툴 6종 조회(≤50ms)"| ANALYSIS
    CHAT -->|"SSE 스트리밍"| FE
    CHAT -.->|"REST"| EXT

    FE -->|"조회(DB read only)"| DB
```



```mermaid
flowchart TD
    FE["클라이언트(FE)<br/>매출분석 · 솔루션 · 챗봇 UI"]

    subgraph BE["Backend (EC2, 장애 격리)"]
        COLLECT["데이터 수집<br/>POS 파서 어댑터"]
        ANALYSIS["분석 모듈<br/>집계·순이익·시간대 분석"]
        SCHED["스케줄러<br/>매일 00:00"]
    end

    subgraph AI["AI Server (별도 EC2, Backend SG만 인바운드 허용)"]
        FORECAST["예측 모듈<br/>Ridge(alpha=12), 7피처"]
        SOLUTION["솔루션 모듈<br/>Claude API, 카드 3장+인사이트"]
        CHAT["챗봇 에이전트<br/>LangGraph 단일 에이전트, 툴 6종"]
    end

    DB[("RDS MySQL<br/>SALES_PREDICTION · SOLUTION_BUNDLE · daily_sales_agg")]
    EXT["외부 API<br/>Claude API / 기상청·상권(v2)"]

    FE -->|"매출 업로드"| COLLECT
    COLLECT --> ANALYSIS

    ANALYSIS -->|"① forecast/batch 호출
    (업로드 1회)"| FORECAST
    FORECAST -->|"predictions 반환"| ANALYSIS
    ANALYSIS -->|"SALES_PREDICTION 저장"| DB

    DB -->|"② 저장된 예측값 조회"| ANALYSIS
    ANALYSIS -->|"③ solutions
    /generate 호출<br/>(전일실적+예측값 결합)"| SOLUTION
    SOLUTION -->|"solutionCards
    (evidence 포함)
    +aiInsight 반환"| ANALYSIS
    ANALYSIS -->|"SOLUTION_BUNDLE 저장

    (evidence 포함)"| DB

    SCHED --> ANALYSIS
    SOLUTION -->|"REST"| EXT

    FE -->|"챗봇 질문"| CHAT
    CHAT -->|"툴 6종 조회(≤50ms)"| ANALYSIS
    CHAT -->|"SSE 스트리밍"| FE
    CHAT -.->|"REST"| EXT

    FE -->|"조회(DB read only)"| DB
```




```mermaid
flowchart TD
    FE["클라이언트(FE)<br/>매출분석 · 솔루션 · 챗봇 UI"]

    subgraph BE["Backend (EC2, 장애 격리)"]
        COLLECT["데이터 수집<br/>POS 파서 어댑터"]
        ANALYSIS["분석 모듈<br/>매출집계·순이익 등 분석"]
        SCHED["스케줄러<br/>매일 00:00"]
        
    end

    subgraph AI["AI Server (별도 EC2, Backend SG만 인바운드 허용)"]
        FORECAST["예측 모듈<br/>Ridge(alpha=12), 7피처"]
        SOLUTION["솔루션 모듈<br/>Claude API, 카드 3장+인사이트"]
        CHAT["챗봇 에이전트<br/>LangGraph 단일 에이전트, 툴 6종"]

    end

    DB[("RDS MySQL<br/>SALES_PREDICTION 
    · SOLUTION_BUNDLE 
    · daily_sales_agg")]
    EXT["외부 API<br/>Claude API / 기상청·상권(v2)"]

    FE -->|"매출 업로드"| COLLECT
    COLLECT --> ANALYSIS
    SCHED --> ANALYSIS

    ANALYSIS <-->|"업로드 시 1회
     forecast/batch 호출 
    · predictions 반환"| FORECAST
    ANALYSIS <-->|"SALES_PREDICTION 저장 
    · 예측값 조회"| DB

    ANALYSIS <-->|"업로드직후+00:00
    solutions/generate 호출 
    · cards+evidence 반환"| SOLUTION
    ANALYSIS -->|"SOLUTION_BUNDLE 저장
    (evidence 포함)"| DB

    SOLUTION -->|"REST"| EXT

    FE -->|"챗봇 질문"| CHAT
    CHAT -->|"툴 6종 조회(≤50ms)"| ANALYSIS
    CHAT -->|"SSE 스트리밍"| FE
    CHAT -.->|"REST"| EXT

    FE -->|"조회(DB read only)"| DB
```

### 구성요소별 도입 이유·효과

| 구성요소 | 도입 이유 | 효과 |
|---|---|---|
| BE/AI 서버 물리 분리 + SG 인바운드 제한 | 배치성(예측·솔루션)과 실시간성(챗봇) 워크로드 혼재 시 장애 전파 위험 | 챗봇/외부 LLM 장애가 매출 예측·조회를 막지 않음 (장애 격리) |
| 예측 vs 솔루션 API 분리 (`forecast/batch` vs `solutions/generate`) | 월 1회 배치 성격의 예측과, 매일 재생성되는 솔루션의 갱신 주기가 다름 | 모델 교체(Ridge→TimesFM-3 등) 시 응답 스키마만 유지하면 BE·FE 무변경 |
| 계산(BE)·해석(LLM) 경계 분리 + `evidence` 구조화 | LLM에 원본 거래 데이터를 주면 토큰 낭비 + 수치 환각 위험 | 입력 토큰 절감, 카드 근거 수치를 항상 역추적 가능 |
| LangGraph 단일 에이전트 + 툴 6종(사전 집계 테이블 조회) | 멀티 에이전트는 LLM 호출 2~3배 증가로 동기 응답 시간 악화 | 툴 개별 응답 목표 50ms 이내, 화면 수치와 챗봇 답변이 구조적으로 일치 |
| 매출=구조화 SQL 조회, 리뷰=벡터 RAG로 이원화(v3) | 매출은 정확도가 생명(근사 검색 불가), 리뷰는 의역·동의어 매칭 필요 | 매출 환각 원천 차단 + 리뷰는 의미 기반 검색으로 답변 구체성 확보(설계 완료, 구현 전) |
| 외부 연동은 MCP 대신 REST + 표준 재시도/백오프 | 내부 도구는 소비자가 챗봇 에이전트 하나뿐이라 MCP 이점(다중 클라이언트 공유) 불성립, 검토한 공공데이터 MCP 서버는 실서비스 부적합 | 프로토콜 오버헤드 없이 지수 백오프·부분 저하 허용으로 외부 API 장애에도 서비스 지속 |

---

## 2. 단계별 설계 적용 결과 요약표

| 단계 | 핵심 결정 | 적용 결과/효과 |
|---|---|---|
| 1. 모델 API 설계 | 예측·솔루션·챗봇 API 3종 분리, BE↔AI 계약 고정(`X-Internal-Api-Key`, `modelVersion` 필드로 교체 흡수) | 모델·프롬프트 교체 시 BE·FE 영향 범위 0 (스키마 불변 시) |
| 2. 추론 성능 최적화 | 사전연산+배치 예측, 집계 테이블 사전 구축, 솔루션 카드 3장 1회 호출, Prompt Caching, SSE 스트리밍 등 10가지 기법 | 예측 MAPE(D+30) 베이스라인 18.62%→**12.61%**(상대 오차 32%↓), 모델 연산 14ms로 전체 파이프라인의 1% 미만 |
| 3. 서비스 아키텍처 모듈화 | 수집/분석/예측/솔루션/보조 5개 모듈로 도메인 분리, 버저닝(`/v1`+`modelVersion`)으로 하위 호환 관리 | 신규 POS 지원 시 파서 어댑터 1개만 추가, 나머지 모듈 무변경 확인 |
| 4. 멀티스텝 파이프라인 | 예측/솔루션/챗봇 3개 독립 파이프라인 설계, 솔루션 재시도 1회 제한, 비재귀(direct) 30일 예측 | 원본 거래 17,125건→일별 176행 집계로 요청 크기 수MB→수KB 절감 |
| 5. 데이터 컨텍스트 보강(RAG)(v3) | 매출=파라미터화 SQL(에이전트 툴 라우팅), 리뷰=MySQL 네이티브 벡터+코사인 검색(안 A) | 리뷰 원문 노출 최대 5건 제한, 응답 목표 50ms 이내로 설계(리뷰 수집 경로 미정으로 구현 전) |
| 6. 표준화된 도구 통합(MCP) | 내부 툴·공공데이터 모두 MCP 대신 REST 채택, Claude API/외부 API별 재시도·rate limit 정책 표준화 | Claude API 429/5xx는 지수 백오프 2~3회, 공공데이터 API 실패 시 해당 필드만 생략(부분 저하 허용) |


---

## 3. 성능/품질 평가 — 오프라인 실험 기준

> 아래는 전부 **설계 검증용 오프라인 실험 수치**다. 실서비스 트래픽 기준 지표(p95 지연, 처리량 등)는 1차 배포(10/2) 이후 실측 예정이며 아직 존재하지 않는다.

| 항목 | 수치 | 근거 |
|---|---|---|
| 예측 모델 정확도 | Ridge MAPE(D+30) 12.61% (베이스라인 Seasonal Naive 18.62% 대비 32%↓) | rolling origin 66회 실측 |
| 예측 모델 비교 | LightGBM 20.49%(베이스라인도 못 이김) / Prophet 15.12%, 25.51s / Ridge 12.61%, 0.94s | 동일 origin·구간 비교 |
| LLM 품질 게이트(로컬 후보, L4 24GB 기준) | qwen3-14b: JSON 10/10, 숫자정합 10/10, 툴선택 6/6 — Claude API(claude-sonnet-4-5)와 객관적 게이트 기준 동급 | 고정 입력 10회 반복 + 챗봇 질의 6종 |
| LLM-as-judge 점수 (로컬 후보) | judge_actionability 최고 2.22 | Claude를 judge로 사용한 자동 채점 |
| 로컬 GPU 도입 비용 비교 | 로컬 상시 가동이 API 대비 19~94배 비쌈, GPU 가동률 실측 2% | v1 트래픽(월 1천~5천건) 기준 |
| 파이프라인 처리량 목표(설계치, 미실측) | 예측/솔루션 조회 p95 <50ms, 분석 API p95 <200ms, 챗봇 TTFB <1.0s, 처리량 3배↑ | 사전연산 배치화 설계 근거 |
| RAG(리뷰) 목표(설계치, 미실측) | 응답 50ms 이내, precision@5 검증 예정 | 매장당 수백~수천 건 규모 가정 |


---

## 4. 프로젝트 수행 회고

**배운 점**
- 공개 벤치마크 순위와 우리 태스크 성능이 어긋난다는 걸 실측으로 확인했다(`ax-4.0-light`가 KMMLU는 Qwen3-14B보다 높지만 숫자정합은 0/10). 자체 실측 없이 벤치마크만 보고 모델을 골랐다면 잘못된 결정을 했을 것이다.
- 데이터가 176행 수준일 때는 사전학습 파운데이션 모델(TimesFM-3)보다 도메인 피처 설계(Ridge)가 우세했다. "최신 모델이 항상 낫다"는 가정은 데이터 규모를 먼저 따져야 성립한다.
- "계산은 코드, 해석은 모델"이라는 원칙 하나가 환각 방지·장애 격리·교체 용이성 세 가지 설계 목표를 동시에 만족시킨다는 것을 1~6단계 전 구간에서 반복 확인했다.

**어려움과 해결 여부**
- LLM 실험 중 judge용 Anthropic API 크레딧이 소진돼 평가 4건이 통째로 날아간 적이 있다 → 실험 전 체크리스트에 잔액 확인을 추가해 해결.
- 모델 비교 도중 프롬프트를 함께 바꿔 v1/v2 결과를 비교할 수 없게 된 적이 있다 → "프롬프트 확정→모델 선정→서빙 조건 결정" 순서(Phase A/B/C)로 재정립해 해결.
- 이번 8단계 작업 초반에 AI-wiki 인덱스에 1~3단계 링크만 걸려 있어 4~6단계 자료 소재를 다시 확인해야 했다 — 위키 문서화 시점과 실제 작업 진행 시점 사이에 지연이 있었던 것으로, 자료 공백은 이번에 확인·해결했다.
- 리뷰 데이터 확보 경로, MySQL 8.x/9.x 여부, 저장 한도·일별 질문 횟수 등 다수 파라미터가 아직 "팀 확정 필요" 상태로 남아 있다 — 미해결.

---

## 5. 향후 개선 제안 및 계획

| 시기 | 계획 |
|---|---|
| 4~5주차 (MVP 개발, ~10/2 배포) | 프롬프트 v2 + 게이트 로직(JSON/숫자정합 검증) 백엔드 이식. 게이트 로직은 그대로 v2의 "로컬 실패 시 API 폴백" 구조로 재사용 예정 |
| 6주차 (1차 배포 직후) | 실사용 로그로 p95 지연·게이트 통과율 실측 → 3장의 "설계치" 지표를 실측치로 교체 |
| 7~9주차 (v2 개발, 2차 배포 10/23) | 로컬 vLLM(qwen3-14b) 카나리 전환, 리뷰 수집 경로 확정 후 RAG(벡터 검색) 실제 구현, MySQL 버전 확인 후 안 A/B/C 중 최종 확정 |
| 7~9주차 (v2 개발, 2차 배포 10/23) | 로컬 후보의 judge_actionability가 목표 미달인 채로 남으면, L4 상시 가동 대신 A100 배치 서빙(월 60h 기준 $44, L4 상시 $214 대비 5배 저렴)으로 전환해 32B급 이상(qwen2.5-32b, kanana-2-30b-a3b, A.X-4.0 등) 모델 재검토 |
| 10~11주차 | KV 캐시·콜드스타트 튜닝, 비용 실측(API 대비 로컬 절감액) 리포트 |
| 장기 | 데이터 1년 축적 후 TimesFM-3·공휴일 정교화 재평가, 트래픽이 손익분기(월 9.4만 건)에 근접하면 로컬 GPU 상시 전환 재검토, 공공데이터 MCP 생태계 성숙 시 MCP 재검토 |


---

## 6. 종합 결론

1~6단계 전 구간에서 "계산(BE)·예측(AI)·해석(LLM)의 물리적 분리"와 "근거(evidence) 구조화"라는 원칙이 일관되게 관철됐고, 각 결정은 추측이 아니라 실측(rolling origin 66회, LLM 8종 실측 게이트, GPU 사이징 실패 사례 등)에 근거했다. 이 덕분에 모델·프롬프트 교체가 서비스 재배포 없이 흡수되고, 외부 LLM 장애가 핵심 기능(매출 조회)을 막지 않는 구조가 만들어졌다.

다만 이는 **"설계의 타당성"**이지 **"서비스의 완성도"**는 아니다. 실제 트래픽 하의 검증은 1차 배포(10/2) 이후에야 시작되며, 리뷰 RAG·로컬 서빙 전환 등 상당 부분은 아직 설계 단계에 머물러 있다. 현재로서는 이 아키텍처가 "타당하다"고 말할 수 있는 근거는 충분하지만, "검증됐다"고 말하기엔 이르다 — 이 구분을 유지하는 것이 이번 8단계 문서의 핵심 전제다.
