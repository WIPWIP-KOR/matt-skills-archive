# 여기야 (Yeogia)
## POS-Free Smart Restaurant Solution

> POS 없는 스마트 매장 솔루션 — 예약 → 주문 → 결제 → 매장 경험을 하나로
>
> 기획서 v1.1 (2026-05-13 업데이트)
> 작성자: KJW (김지누)
>
> v1.0 → v1.1 변경: 기획서 빈 항목 채움, 의사결정 결과 반영, 카페+브런치 1호 매장 컨텍스트 추가. 자세한 결정 내역은 [`decisions.md`](./decisions.md), 도메인 용어는 [`CONTEXT.md`](./CONTEXT.md) 참고.

---

## 1. 서비스 개요

### 1.1 비전

POS 장비와 키오스크 없이, 웹과 태블릿 하나만으로 매장을 운영할 수 있는 스마트 레스토랑 솔루션. 손님의 스마트폰이 곧 키오스크가 되는 새로운 매장 경험.

### 1.2 핵심 컨셉

- **키워드**: POS-Free, 하드웨어 제로, 웹 기반, QR 중심
- **타겟**: 소규모 식당, 1인 카페, 푸드트럭, 팝업스토어
- **차별점**: 캐치테이블은 예약까지, 여기야는 예약→주문→결제→매장관리 풀플로우
- **글로벌 대비**: `.com` 도메인 + 다국어 구조 + 이메일/구글/카카오 인증

### 1.3 기존 서비스 비교

| 항목 | 캐치테이블 | 배민/요기요 | 여기야 |
|---|---|---|---|
| 예약 | ✅ | ❌ | ✅ |
| 매장 내 주문 | ❌ | ❌ | ✅ |
| 사전 주문 + 매장 픽업 | ❌ | ❌ | ✅ |
| 테이크아웃 | ❌ | ✅ (배달 위주) | ✅ |
| POS 대체 | ❌ | ❌ | ✅ |
| 외국인 친화 | ❌ | △ | ✅ |

---

## 2. 사용자 플로우

### 2.1 손님 플로우

**A. 사전 주문 (매장 방문 전)**
1. 웹에서 매장 검색 및 선택
2. 메뉴 확인 및 주문할 메뉴 선택
3. 인원수 입력 → **시스템이 적합 테이블 자동 배정** (`capacity ≤ 인원수+2`)
4. 온라인 결제 (카드/Apple Pay)
5. 노쇼 정책 동의 (환불 없음 명시)
6. 예상 조리 시간 확인
7. 매장 도착 → 배정된 테이블로 이동 → 음식 서빙

**B. 현장 주문 (예약 없이 방문)**
1. 매장 입구 QR 스캔
2. 실시간 테이블 현황 확인
3. 빈 테이블 선택 후 자리 이동
4. 테이블 QR 스캔 또는 웹에서 메뉴 선택
5. (혼합 주문 시) 서빙 방식 선택: 음료 먼저 픽업 vs 한 번에 자리로
6. 주문 + 결제
7. 음료는 픽업 카운터에서, 브런치는 자리로 서빙

**C. 테이크아웃**
1. 사전 주문 또는 현장 QR 스캔
2. 메뉴 선택 + 결제
3. 매장 픽업 카운터에서 받음
4. (사전 주문 시) 완료 알림 웹 푸시 받고 방문

**D. 만석 시 (대기) — Phase 2**
1. 입구 QR 스캔 → 모든 테이블 사용 중 확인
2. 각 테이블별 음식 나온 시간 확인 (예상 대기시간 판단 근거)
3. 대기 등록 or 다른 매장 이동
4. 대기 중 미리 메뉴 확인 및 주문+결제 가능
5. 자리 배정 시 웹 푸시 알림

### 2.2 사장님 플로우

1. 태블릿 웹 대시보드 접속
2. 아침: 메뉴별 일일 한정 수량 설정
3. 실시간 주문 알림 수신 (테이블 번호 + 메뉴 + 서빙 방식 표시)
4. 주문 확인 → 조리 시작 → 서빙 완료 → 식사 완료 상태 변경
5. 실시간 테이블 현황 모니터링 (빈 자리/주문 중/식사 중/수동 점유)
6. (Phase 2) 대기 명단 관리

### 2.3 사전 주문 도착 매칭

- 손님이 사전 주문 시점에 인원수 입력 → 시스템이 테이블 자동 배정
- `capacity >= 인원수 AND capacity <= 인원수 + 2` 조건 만족 테이블 할당
- 만족 테이블 없으면 사전 주문 불가, 다른 시간대 권유
- 노쇼 시 환불 없음 (사전 공지 + 약관 동의 필수)

### 2.4 테이블 매칭 충돌 (현장 주문)

매장 설정에 따라:
- `first_come` (기본): 선착순 — 먼저 누른 사람이 차지
- `manual_approval`: 사장님 승인 후 확정
- `auto_reassign`: 충돌 시 시스템이 자동으로 다른 빈 테이블 할당

---

## 3. 핵심 기능

### 3.1 손님용 웹

- 매장 검색 및 정보 확인 (메뉴, 위치, 영업시간)
- QR 스캔 (입구 QR: 테이블 선택 + 대기 / 테이블 QR: 바로 주문)
- 실시간 테이블 현황 확인 (빈 자리/사용 중/수동 점유 + 음식 나온 시간)
- 메뉴 선택 및 주문 (옵션: 사이즈, 샷 추가, HOT/ICE 등)
- 매장/포장 선택 (테이크아웃 가능 메뉴만)
- 일일 한정 수량 표시 ("○개 남음" — 5개 이하 시)
- 서빙 방식 선택 (혼합 주문 시): 음료 먼저 픽업 vs 한 번에 자리로
- 온라인 결제 (카드, Apple Pay)
- 예상 조리 시간 안내
- 조리/픽업 상태 실시간 알림 (웹 푸시)
- 인증: 비회원(이메일) / 카카오 로그인 / 구글 로그인
- 다국어: 한국어 (MVP), 영어/일본어/중국어 (Phase 2~3)
- (Phase 2) 대기 등록 및 순번 실시간 확인
- (Phase 2) 예약 기능

### 3.2 사장님용 웹 대시보드

- 실시간 테이블 현황 (빈 자리: 초록 / 주문 접수: 노랑 / 식사 중: 빨강 / 수동 점유: 회색)
- 주문 목록 및 실시간 알림 (픽업/서빙 색상 구분)
- 조리 상태 관리 (접수 → 조리 중 → 완료 → 서빙 → 식사 완료)
- 강제 환불 (조리 시작 이후 문제 발생 시 사장님 권한)
- 매장 전체 주문 마감 토글
- 테이블 수동 점유/해제 (POS 병행 운영 대응)
- 메뉴 등록/수정/삭제
  - 조리 시간 설정
  - 서빙 타입 (pickup / table_service)
  - 테이크아웃 가능 여부
  - 메뉴 옵션 (사이즈, 추가 옵션 등)
  - 일일 한정 수량
- QR 코드 생성 및 인쇄 (입구용 + 테이블별)
- 매장 설정
  - 테이블 배정 모드 (선착순/승인/자동재배정)
  - 음료 미지근 안내 표시 ON/OFF
- (Phase 2) 매출 통계
- (Phase 2) 대기 명단 관리

### 3.3 예상 조리 시간 시스템

메뉴 등록 시 조리 시간을 함께 입력하고, 현재 밀린 주문 수를 반영하여 예상 조리 시간을 자동 계산. 데이터 축적 시 AI 기반 예측으로 확장 가능.

### 3.4 일일 한정 수량 시스템

- 사장님이 아침에 메뉴별로 "오늘 만들 수 있는 수량" 설정
- 주문 시 자동 차감
- 5개 이하부터 손님 화면에 "○개 남음" 표시 (구매 유도 + 투명성)
- 0개 시 자동 품절 처리
- POS 병행 매장은 보수적으로 설정 (예: 하루 30개 중 10개만 우리 채널에 할당)

### 3.5 대기 정보 시스템 (Phase 2)

대기 시 각 테이블별 음식 나온 시간을 표시하여 손님이 예상 대기 시간을 스스로 판단할 수 있게 함.

---

## 4. QR 코드 체계

### 4.1 입구 QR

- **용도**: 테이블 선택, 대기 등록, 사전 주문 테이블 확인
- **포함 정보**: 매장 ID
- **URL**: `https://yeogia.com/store/{store_id}`
- 스캔 시 실시간 테이블 현황 페이지로 이동

### 4.2 테이블 QR

- **용도**: 해당 테이블에서 바로 주문
- **포함 정보**: 매장 ID + 테이블 번호
- **URL**: `https://yeogia.com/store/{store_id}/table/{table_id}`
- 스캔 시 해당 테이블의 메뉴 페이지로 바로 이동

---

## 5. 기술 스택

| 영역 | 선택 |
|---|---|
| 프레임워크 | Next.js 15 (App Router) |
| 언어 | TypeScript |
| DB / Realtime / Auth | Supabase (Postgres + Realtime + Auth) |
| 결제 | 토스페이먼츠 SDK |
| 호스팅 | Vercel |
| 스타일 | Tailwind CSS v4 |
| UI 컴포넌트 | shadcn/ui |
| 폼 / 검증 | React Hook Form + Zod |
| 푸시 알림 | Web Push API (네이티브) |
| QR 생성 | `qrcode` npm |
| 다국어 | `next-intl` |
| 테스트 | Vitest + Playwright |
| 에러 모니터링 | Sentry (무료 티어) |
| 트래픽 분석 | Vercel Analytics (무료) |

**아키텍처**: 단일 Next.js 앱 (`/store/...` 손님, `/admin/...` 사장님), Supabase 클라이언트 직접 사용 (ORM 없음), 상태관리 라이브러리 없음.

---

## 6. 데이터 모델

### 6.1 stores (매장)
```
id, name, address, phone, business_hours, table_count, created_at
+ table_assignment_mode  -- 'first_come' | 'manual_approval' | 'auto_reassign'
+ show_lukewarm_warning  -- boolean
+ accepting_orders       -- boolean (매장 전체 주문 마감)
```

### 6.2 tables (테이블)
```
id, store_id, table_number, status, qr_code, current_order_id
+ capacity         -- int (수용 인원)
+ manual_occupied  -- boolean (사장님 수동 점유)
```
`status`: `empty` | `reserved` | `occupied` | `manual_occupied`

### 6.3 menus (메뉴)
```
id, store_id, name, description, price, category, image_url,
cooking_time_minutes, is_available
+ serving_type            -- 'pickup' | 'table_service'
+ takeout_available       -- boolean
+ daily_stock_limit       -- int | null
+ daily_stock_remaining   -- int | null
+ low_stock_threshold     -- int (기본 5)
```

### 6.4 menu_options (메뉴 옵션) — 신규
```
id, menu_id, option_name, option_values (JSON),
is_required, sort_order
```
예시 `option_values`: `[{"name": "S", "price": 0}, {"name": "M", "price": 500}, {"name": "L", "price": 1000}]`

### 6.5 orders (주문)
```
id, store_id, table_id, status, total_amount, paid_at, created_at
+ order_type             -- 'pre_order' | 'on_site' | 'takeout'
+ serving_preference     -- 'pickup_first' | 'serve_together' | null
+ expected_arrival_time  -- timestamp | null
+ no_show_at             -- timestamp | null
+ user_id                -- uuid | null (Supabase Auth)
+ guest_email            -- text | null (비회원)
```
`status`: `pending` | `confirmed` | `cooking` | `served` | `completed` | `cancelled`

### 6.6 order_items (주문 상세)
```
id, order_id, menu_id, quantity, price
+ selected_options  -- JSON (선택한 옵션들)
```

### 6.7 waitlist (대기) — Phase 2
```
id, store_id, customer_token, party_size, status, order_id, created_at
```

---

## 7. 수익 모델

**MVP: 무료 베타** — 운영비 0원 유지 전략.

- Vercel 무료 티어 (월 100GB 대역폭)
- Supabase 무료 티어 (DB 500MB, MAU 5만)
- 토스페이먼츠 PG 수수료는 매장이 직접 부담 (우리 비용 X)

**유료화 시점**: 매장 10~20개, 월 주문 1만건 초과 시 재논의.

**기존 POS 대비 매장 절감**: 월 5~10만원 임대료 + 키오스크 200~500만원 절감.

---

## 8. MVP 범위

### 8.1 MVP 핵심 기능

**사장님:**
- 매장 등록 + 매장 설정 (배정 모드, 미지근 안내)
- 메뉴 관리 (조리 시간, 서빙 타입, 옵션, 일일 한정 수량)
- 테이블 설정 (수용 인원 포함)
- QR 코드 생성 (입구 + 테이블별)
- 실시간 주문 수신 + 테이블 현황 대시보드
- 테이블 수동 점유/해제 (POS 병행)
- 매장 전체 주문 마감 토글
- 강제 환불

**손님:**
- QR 스캔 → 메뉴 조회 → 옵션 선택 → 주문 → 온라인 결제 (카드 + Apple Pay)
- 매장/포장 선택
- 인원수 기반 자동 테이블 배정 (사전 주문)
- 입구 QR → 테이블 현황 확인 → 테이블 선택
- 혼합 주문 시 서빙 방식 선택
- 예상 조리 시간 안내
- 픽업 완료 웹 푸시 알림
- 일일 한정 수량 "○개 남음" 표시
- 인증: 비회원(이메일) / 카카오 / 구글
- 다국어 구조 (한국어만 채움)

### 8.2 확장 기능 (Phase 2+)

- 예약 기능
- 대기 시스템 (대기 등록, 테이블별 음식 나온 시간 표시)
- 매출 통계 및 분석 대시보드
- 단골 관리 / 마케팅 도구 (카카오 알림톡 등)
- AI 기반 조리 시간 예측
- Alipay+ / WeChat Pay 결제 (외국인 유입 늘면)
- 영어 / 일본어 / 중국어 번역
- 네이티브 앱 (사용자 확대 시)

---

## 9. 매장 도입 요건

### 9.1 필수 장비

- 태블릿 1대 (주문 수신용, 기존 보유 태블릿 활용 가능)
- Wi-Fi 환경
- QR 코드 인쇄물 (입구 + 테이블별)

### 9.2 불필요 장비

POS 단말기, 키오스크, 카드 단말기, 주방 프린터 — 모두 태블릿 화면으로 대체.

### 9.3 POS 병행 운영 (1호 매장 기본)

기존 POS를 그대로 두고 여기야를 보조 채널로 도입:
- POS: 매장 내 카운터 직접 주문 처리
- 여기야: QR 사전주문 + 테이블 QR 셀프주문 + 테이크아웃

매출 집계는 사장님이 두 채널 합산. 재고는 일일 한정 수량으로 보수적 할당. 테이블 점유는 사장님이 우리 대시보드에서 수동 표시 가능.

### 9.4 초기 도입 비용

거의 0원 (Wi-Fi + 기존 태블릿 활용 시).
POS 대비 절감 효과: 월 5~10만원 임대료 + 키오스크 200~500만원 절감.

---

## 10. 개발자 강점

- SCO(Self-Checkout) / POS / 키오스크 개발 경험 (FutureGen Commerce, 신세계그룹)
- 결제 플로우 및 매장 운영 도메인 이해
- 접근성(장차법) 구현 경험 → 범용성 높은 UI/UX 설계 가능
- Next.js + Supabase + Vercel 스택 개발 경험
- 초기 비용 최소화 전략 (Vercel 무료 티어, Supabase 무료 티어 활용)

---

## 11. 향후 계획

| Phase | 내용 |
|---|---|
| **Phase 1 (MVP)** | 핵심 기능 개발 → 1호 매장 (지인 카페+브런치) 베타 운영 |
| **Phase 2** | 대기 시스템, 예약 기능, 영어 번역 추가, 카카오 알림톡 |
| **Phase 3** | 매출 분석, 단골 관리, AI 조리 시간 예측, 일본어/중국어 추가, Alipay+/WeChat Pay |
| **Phase 4** | 네이티브 앱 출시 및 서비스 확장 |
