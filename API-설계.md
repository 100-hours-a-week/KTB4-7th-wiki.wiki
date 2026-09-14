# 2단계: API 설계

## 1. API 설계 원칙

- Base URL: `/v{release}`
- 인증 방식: 로그인 성공 후 발급하는 **세션 쿠키 기반 인증**
- 세션은 MVP에 한정하지 않고 모든 버전의 공통 인증 방식으로 관리한다.
- 회원가입 2단계의 매장 정보 등록만 예외적으로 `Signup-Token` 헤더를 사용한다.
- MVP에서는 매출 업로드, 분석, 당일 AI 솔루션 생성을 동기로 처리한다.
- 향후 처리 시간과 작업량 증가 확인하고 비동기 처리로 확장한다.
- GET·DELETE 요청은 Request Body를 사용하지 않는다.
- 수정은 전체 교체가 아닌 변경 필드만 전달하므로 `PATCH`를 사용한다.

| HTTP Method | 용도 |
| --- | --- |
| `GET` | 리소스 조회, 목록 조회 |
| `POST` | 회원가입, 로그인, 업로드, AI 생성 등 리소스 생성·동작 실행 |
| `PATCH` | 비밀번호, 매장 정보, 알림 설정 등 일부 수정 |
| `DELETE` | 회원 탈퇴, 메뉴 삭제, 저장 솔루션 삭제 |

---

## 2. 공통 응답 및 상태 코드

### 성공 상태 코드

| 상태 코드 | 의미 |
| --- | --- |
| `200` | 조회 또는 처리 성공 |
| `201` | 리소스 생성 성공 |
| `202` | 요청 접수 성공 |
| `204` | 성공, 응답 본문 없음 |
| `302` | 외부 인증 후 프론트엔드 화면으로 리다이렉트 |

### 오류 상태 코드

| 상태 코드 | 의미 |
| --- | --- |
| `400` | 요청 형식 또는 값 오류 |
| `401` | 세션 인증 필요 |
| `403` | 리소스 접근 권한 없음 |
| `404` | 리소스 없음 |
| `409` | 중복 가입·중복 작업 등 상태 충돌 |
| `410` | 재설정 토큰·가입 토큰 등 만료 |
| `413` | 업로드 파일 용량 초과 |
| `415` | 지원하지 않는 파일 형식 |
| `416` | 조회 가능한 매출 기간 초과 |
| `422` | 도메인 유효성 검증 실패 |
| `423` | 로그인·비밀번호 인증 시도 제한 |
| `429` | 요청 횟수 제한 |
| `500` | 서버 또는 AI 처리 오류 |
| `502` | 외부 제공자 연동 실패 |
| `504` | AI 처리 시간 초과 |

### 오류 응답 형식

    {
      "message": "사용자에게 보여줄 한글 안내 문구"
    }

필요한 경우 `retryAfterSeconds`, `status`, `failReason` 등의 추가 필드를 포함한다.

---

## 3. API 목록

### 3.1 AUTH · 인증 및 계정

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 로그인 | `POST` | `/v1/auth/login` | 이메일·비밀번호 로그인 및 세션 쿠키 발급 |
| 로그아웃 | `POST` | `/v1/auth/logout` | 서버 세션 종료 및 쿠키 만료 |
| 회원가입 1단계 | `POST` | `/v1/auth/signup/account` | 계정 정보·약관 동의 검증 및 가입 초안 생성 |
| 회원가입 최종 | `POST` | `/v1/auth/signup/business` | 매장 정보 입력 후 사용자·매장 정보 생성 |
| 내 정보 조회 | `GET` | `/v1/users/me` | 세션 사용자 정보 및 대표 매장 조회 |
| 회원 탈퇴 | `DELETE` | `/v1/users/me` | 계정 논리 삭제 및 전체 세션 종료 |
| 비밀번호 변경 | `PATCH` | `/v1/users/me/password` | 현재 비밀번호 검증 후 새 비밀번호 적용 |
| 비밀번호 재설정 메일 | `POST` | `/v1/auth/password-reset/email` | 일회용 재설정 링크 발송 |
| 비밀번호 재설정 | `PATCH` | `/v1/auth/password-reset` | 토큰 검증 후 비밀번호 변경 |
| 토스 인증 콜백 | `GET` | `/v2/auth/toss/callback` | 토스 본인인증 완료 후 로그인 또는 가입 흐름 연결 |

#### 로그인 요청 예시

    {
      "email": "example@email.com",
      "password": "Password123!"
    }

#### 로그인 성공 응답 예시

    {
      "message": "로그인에 성공했습니다.",
      "user": {
        "id": 1,
        "email": "example@email.com",
        "name": "홍길동"
      }
    }

---

### 3.2 STORE · 매장 관리

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 주소 검색 | `GET` | `/v1/addresses/search` | 주소 검색 및 페이지네이션 조회 |
| 매장 정보 조회 | `GET` | `/v1/stores/me` | 세션 사용자 매장 정보 조회 |
| 매장 정보 수정 | `PATCH` | `/v1/stores/me` | 매장명·주소·영업시간 등 일부 수정 |
| 메뉴 목록 조회 | `GET` | `/v2/menus` | 매장 메뉴 조회 |
| 메뉴 등록 | `POST` | `/v2/menus` | 메뉴 생성 |
| 메뉴 수정 | `PATCH` | `/v2/menus/{menuId}` | 메뉴명·가격·판매 상태 수정 |
| 메뉴 삭제 | `DELETE` | `/v2/menus/{menuId}` | 메뉴 단건 삭제 |
| 메뉴판 OCR 요청 | `POST` | `/v2/menu-images` | 메뉴판 이미지 업로드 및 OCR 작업 생성 |
| OCR 결과 조회 | `GET` | `/v2/menu-images/{menuImageId}` | OCR 처리 상태 및 메뉴 후보 조회 |

---

### 3.3 SALES · 매출 업로드 및 분석

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 매출 파일 업로드 | `POST` | `/v1/sales/uploads` | 월별 매출 파일 업로드 및 분석 시작 |
| 업로드 목록 조회 | `GET` | `/v1/sales/uploads` | 월별 업로드 이력 조회 |
| 업로드 상태 조회 | `GET` | `/v1/sales/uploads/{uploadId}/status` | 업로드·검증·분석 진행 상태 조회 |
| 매출 분석 조회 | `GET` | `/v1/sales/analyses` | 기간별 KPI·메뉴 성과·AI 인사이트 조회 |
| 순수익 분석 | `GET` | `/v2/sales/profit-analyses` | 비용 정보 기반 순수익 분석 조회 |
| 리뷰 분석 조회 | `GET` | `/v3/sales/review-analyses/latest` | 최신 리뷰 수집·감성 분석 결과 조회 |
| 매출 달력 조회 | `GET` | `/v3/sales/calendar` | 월별 일자 단위 매출 달력 조회 |
| 일별 매출 상세 | `GET` | `/v3/sales/calendar/days/{date}` | 특정 일자의 매출·주문·분석 요약 조회 |

#### 매출 분석 조회 파라미터

| 파라미터 | 필수 | 설명 |
| --- | --- | --- |
| `periodType` | 필수 | `TODAY`, `THIS_WEEK`, `THIS_MONTH`, `CUSTOM` |
| `startDate` | CUSTOM일 때 필수 | 조회 시작일 |
| `endDate` | CUSTOM일 때 필수 | 조회 종료일 |

---

### 3.4 SOL · AI 솔루션 및 챗봇

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 오늘의 솔루션 조회 | `GET` | `/v1/solutions/today` | 당일 생성된 솔루션 조회 |
| 솔루션 저장 | `POST` | `/v1/saved-solutions` | 특정 솔루션 저장 |
| 저장 솔루션 목록 | `GET` | `/v1/saved-solutions` | Cursor 기반 저장 목록 조회 |
| 저장 솔루션 삭제 | `DELETE` | `/v1/saved-solutions` | `savedIds`로 다중 삭제 |
| 챗봇 메시지 전송 | `POST` | `/v1/chat/messages` | 사용자 질문 전송 및 AI 답변 생성 |
| 챗봇 대화 내역 | `GET` | `/v1/chat/messages` | Cursor 기반 대화 이력 조회 |

---

### 3.5 NOTI · 알림

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 알림 목록 조회 | `GET` | `/v1/notifications` | 읽음 상태·Cursor 기반 알림 목록 조회 |
| 알림 읽음 처리 | `PATCH` | `/v1/notifications` | 화면에 표시된 읽지 않은 알림 처리 |
| 알림 설정 조회 | `GET` | `/v1/notification-preferences` | 유형별 수신 설정 조회 |
| 알림 설정 수정 | `PATCH` | `/v1/notification-preferences` | 유형별 수신 여부 변경 |

#### 알림 목록 파라미터

| 파라미터 | 필수 | 설명 |
| --- | --- | --- |
| `readStatus` | 선택 | 읽음·읽지 않음 상태 필터 |
| `cursor` | 선택 | 다음 목록 조회 커서 |
| `size` | 선택 | 기본 20, 최대 50 |

---

### 3.6 RANK · 성장 랭킹 — V2

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 성장 랭킹 조회 | `GET` | `/v2/rankings/growth` | 이번 달 또는 지난달 성장 랭킹 조회 |

| 파라미터 | 필수 | 설명 |
| --- | --- | --- |
| `period` | 선택 | `THIS_MONTH`, `LAST_MONTH` |

- 다른 매장의 실제 매장명, 사업자 정보, 매출액은 반환하지 않는다.
- 랭킹에는 익명 닉네임, 순위, 성장률만 노출한다.
- 랭킹 변동 알림은 별도 API를 만들지 않고 `notifications` API를 재사용한다.

---

## 4. 페이징 및 조회 정책

| 대상 | 방식 | 기본값 | 최대값 |
| --- | --- | --- | --- |
| 주소 검색 | Cursor | 10 | 10 |
| 저장 솔루션 목록 | Cursor | 10 | 20 |
| 알림 목록 | Cursor | 20 | 50 |
| 챗봇 대화 내역 | Cursor | 20 | - |
| 매출 업로드 이력 | Page | 1페이지, 10개 | 최대 5페이지 |

- 목록 정렬은 최신순·랭킹순 등 업무 목적에 맞는 고정 정렬을 기본으로 한다.
- `sort` 파라미터는 MVP에서 제공하지 않으며, 필요 시 확장한다.

---

## 5. 참고 문서

- [API 설계서](https://docs.google.com/spreadsheets/d/1rmT9X-Z9pL4gB3M1ZuHCPky8Lvoq0sL9T687qhKlgKQ/edit?hl=ko&gid=1109075118#gid=1109075118)
- [API 정의서](https://www.notion.so/API-3d57f3faed48806bb27fd7f04ba53d5a?source=copy_link)