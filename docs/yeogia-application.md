# matt-skills-archive → yeogia 적용 가이드

`wipwip-kor/matt-skills-archive`의 14개 활성 스킬을 자매 저장소 `wipwip-kor/yeogia`(POS-Free 스마트매장 솔루션)에 어떻게 도입할지 정리한 분석 문서.

---

## 1. 요약

yeogia는 **Next.js 14+ / Tailwind / Supabase(Postgres + Realtime) / 토스페이먼츠 / Vercel** 기반의 POS-Free 레스토랑 웹앱이다. 도메인 용어 폭이 크고(입구QR vs 테이블QR, 사전주문 vs 현장주문 vs 대기, 사전주문→테이블 자동매칭), 결제·상태머신·실시간 동기화가 핵심이라 다음 스킬이 가장 가치 높다.

**1순위 6개** — `setup-matt-pocock-skills`, `grill-with-docs`, `tdd`, `to-prd`, `to-issues`, `diagnose`
**보조 2개** — `caveman`, `handoff`

---

## 2. matt-skills-archive 인벤토리

활성 스킬(`.claude-plugin/plugin.json` 등록, 총 14개):

### Engineering (10)

| 스킬 | 한 줄 요약 |
|---|---|
| [`setup-matt-pocock-skills`](../skills/engineering/setup-matt-pocock-skills/SKILL.md) | repo별 설정(이슈 트래커, triage 라벨, 도메인 문서 경로) 스캐폴드. 다른 스킬 전제 |
| [`grill-with-docs`](../skills/engineering/grill-with-docs/SKILL.md) | 도메인 모델 대조 심문, `CONTEXT.md`/ADR 인라인 업데이트 |
| [`to-prd`](../skills/engineering/to-prd/SKILL.md) | 대화 맥락을 PRD로 정리해 이슈 발행 |
| [`to-issues`](../skills/engineering/to-issues/SKILL.md) | PRD/계획을 vertical slice 이슈로 분해 |
| [`triage`](../skills/engineering/triage/SKILL.md) | state machine 라벨로 이슈 분류 |
| [`tdd`](../skills/engineering/tdd/SKILL.md) | red-green-refactor, public interface 테스트 |
| [`diagnose`](../skills/engineering/diagnose/SKILL.md) | 6단계 버그 진단(재현→가설→계측→수정→회귀) |
| [`improve-codebase-architecture`](../skills/engineering/improve-codebase-architecture/SKILL.md) | deepening 기회 탐색 |
| [`zoom-out`](../skills/engineering/zoom-out/SKILL.md) | 좁은 코드를 시스템 맥락에서 설명 |
| [`prototype`](../skills/engineering/prototype/SKILL.md) | 던질 프로토타입(터미널 앱 또는 UI 변형) 생성 |

### Productivity (4)

| 스킬 | 한 줄 요약 |
|---|---|
| [`grill-me`](../skills/productivity/grill-me/SKILL.md) | 일반 결정 트리 심문(코드 외) |
| [`caveman`](../skills/productivity/caveman/SKILL.md) | 토큰 ~75% 절감 압축 응답 모드 |
| [`handoff`](../skills/productivity/handoff/SKILL.md) | 현재 대화를 핸드오프 문서로 압축 |
| [`write-a-skill`](../skills/productivity/write-a-skill/SKILL.md) | 새 스킬 작성용 메타 스킬 |

### Misc (4)

`git-guardrails-claude-code`, `migrate-to-shoehorn`, `scaffold-exercises`, `setup-pre-commit`

### 비활성 (plugin.json 미등록)

- `personal/` (2): edit-article, obsidian-vault
- `in-progress/` (4): review, writing-beats, writing-fragments, writing-shape
- `deprecated/` (4): design-an-interface, qa, request-refactor-plan, ubiquitous-language

### 이 fork의 의도적 배제 (`.out-of-scope/`)

1. **mainstream-issue-trackers-only** — GitHub/GitLab/로컬 markdown만 지원(Jira/Linear 등 제외)
2. **question-limits** — grill 계열 스킬에 질문 횟수 상한 적용
3. **setup-skill-verify-mode** — 셋업 후 자동 검증 단계 없음
4. ADR `explicit-setup-pointer-only-for-hard-dependencies` — 진짜 막힐 때만 setup을 하드 의존성으로 표시

---

## 3. yeogia 기획서 요약

출처: `POS_Free_스마트매장_기획서_v1.0`

- **컨셉**: POS/키오스크 없이 웹+태블릿만으로 운영하는 매장. 손님 스마트폰이 키오스크 역할
- **타겟**: 소규모 식당, 1인 카페, 푸드트럭, 팝업스토어
- **차별점**: 캐치테이블(예약)과 테이블오더(주문)를 합친 풀플로우 (예약→주문→결제→매장관리)
- **스택**: Next.js 14+ App Router / Tailwind / Supabase (Postgres + Realtime) / 토스페이먼츠 / Vercel
- **사용자 플로우**: 사전주문 / 현장주문 / 대기 3가지
- **QR 체계**:
  - 입구 QR — 매장 ID 인코딩, 실시간 테이블 현황 페이지
  - 테이블 QR — 매장+테이블 ID 인코딩, 해당 테이블 메뉴 페이지
- **데이터 모델**: stores / tables / menus / orders / order_items / waitlist
- **MVP 5항목**:
  1. 매장·메뉴·테이블·QR 셋업 (사장님)
  2. 실시간 주문 수신 + 테이블 현황 대시보드 (사장님)
  3. QR 스캔 → 메뉴 → 주문 → 온라인 결제 (손님)
  4. 입구 QR → 테이블 현황 확인 → 테이블 선택 (손님)
  5. 예상 조리 시간 안내

---

## 4. 스킬 ↔ yeogia 작업 매핑

### 4.1 도메인 용어 정리 → `grill-with-docs`

yeogia에는 헷갈리기 쉬운 쌍이 많다:

- "입구 QR" vs "테이블 QR" (URL/권한/동작이 다름)
- "사전주문"(pre-order) vs "현장주문"(walk-in)
- "사전주문이 빈 테이블에 자동 매칭"되는 **테이블 매칭** 흐름
- 주문 상태 5단계(pending/confirmed/cooking/served/completed) ↔ 테이블 상태 3단계(empty/occupied/reserved)의 동기화 규칙
- "대기 중 미리 주문+결제" → 자리 배정 시 매칭

`grill-with-docs`로 `CONTEXT.md`를 한 번 잘 만들어두면 매 세션 토큰과 혼선이 크게 줄어든다.

### 4.2 MVP 분해 → `to-prd` + `to-issues`

기획서 8.1의 MVP 5항목을 vertical slice 이슈로 분해:

| 슬라이스 | 핵심 |
|---|---|
| 매장/메뉴/테이블 CRUD + QR 생성 | 사장님 온보딩 |
| 입구 QR 랜딩 + 실시간 테이블 현황 | Supabase Realtime 구독 |
| 테이블 QR 메뉴 → 주문 → 결제 | 토스페이먼츠 연동 |
| 사장님 대시보드 실시간 주문 수신 | Realtime 양방향 |
| 조리 시간 안내 (메뉴 정의값 + 밀린 주문 반영) | 계산 로직 |

### 4.3 결제·상태머신·동시성 → `tdd`

가장 버그가 잘 나는 영역:

- 결제 ↔ 주문 생성 트랜잭션 (실패 처리, 환불, 멱등성)
- 테이블 상태 ↔ 주문 상태 동기화
- 동시성 — 두 손님이 같은 빈 테이블 선택
- 대기 → 좌석 배정 → 기존 주문 매칭

`tdd`의 red-green-refactor + public interface 테스트가 가장 잘 맞는 영역.

### 4.4 Realtime 디버깅 → `diagnose`

Supabase Realtime 구독은 미묘한 누락/중복 이벤트가 발생하기 쉽다. 6단계 진단(피드백 루프 구축 → 재현 → 가설 → 계측 → 수정 → 회귀 테스트)이 이런 비결정적 버그에 적합.

### 4.5 세션 운영 → `caveman` + `handoff`

- `caveman` — 긴 개발 대화의 토큰 절감
- `handoff` — 세션 종료 시 다음 세션 인계

---

## 5. 도입 순서

### 1순위 (도입 직후 바로)

1. `setup-matt-pocock-skills` — 필수, 첫 실행
2. `grill-with-docs` — CONTEXT.md 초안 작성
3. `to-prd` + `to-issues` — MVP 5항목 분해
4. `tdd` — 결제/상태머신 작업 시작과 함께
5. `diagnose` — Realtime 작업 진입과 함께
6. `caveman` + `handoff` — 세션 운영 보조

### 2순위 (MVP 안정화 이후)

- `triage` — 이슈가 누적되기 시작하면
- `improve-codebase-architecture` — 코드베이스 성장 후 며칠~몇 주마다 정기 실행
- `zoom-out`, `prototype` — 필요할 때 호출

### 보류

- `misc/` 4개 — 매우 특수한 상황용 (필요 시 `setup-pre-commit` 정도만 고려)
- `personal/`, `in-progress/`, `deprecated/` — 무시

---

## 6. 도입 방법

원본 Matt Pocock 저장소가 아니라 이 fork(`wipwip-kor/matt-skills-archive`)를 쓰려면 두 가지 경로가 있다.

### 6.1 권장: 직접 클론 + `scripts/link-skills.sh` 심볼릭 링크

```bash
# 1. fork 클론 (yeogia 저장소 옆에)
git clone https://github.com/wipwip-kor/matt-skills-archive.git

# 2. yeogia로 이동
cd yeogia

# 3. matt-skills-archive의 헬퍼로 활성 스킬을 ~/.claude/skills/ 등에 링크
bash ../matt-skills-archive/scripts/link-skills.sh
```

### 6.2 대안: skills.sh 설치 (원본 Matt Pocock 스킬 사용)

```bash
npx skills@latest add mattpocock/skills
```

이 fork의 `.out-of-scope/` 항목 3가지가 필요 없다면 원본을 그대로 써도 됨.

---

## 7. 다음 액션 (yeogia에서)

1. yeogia 저장소에 스킬 설치 (위 6.1 또는 6.2)
2. yeogia에서 `/setup-matt-pocock-skills` 실행:
   - 이슈 트래커: **GitHub Issues** 선택
   - triage 라벨: 본인 워크플로우에 맞게 (`needs-triage`, `ready-for-afk` 등)
   - 도메인 문서 경로: `docs/` 권장
3. `/grill-with-docs`로 yeogia의 첫 `CONTEXT.md` 작성:
   - 입구 QR / 테이블 QR / 사전주문 / 현장주문 / 대기 / 테이블 매칭 / 주문 상태머신 정의
4. `/to-prd` + `/to-issues`로 MVP 5항목을 vertical slice 이슈로 등록
5. 결제·Realtime 코드 작성 시 `/tdd` 루프 사용
6. Realtime 버그 발생 시 `/diagnose` 호출

---

## 참고

- 원본 Matt Pocock skills: https://github.com/mattpocock/skills
- 이 fork의 README: [README.md](../README.md)
- 도메인 용어집 예: [CONTEXT.md](../CONTEXT.md)
- ADR: [docs/adr/](./adr/)
