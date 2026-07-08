# design-director 스킬 — 설계 스펙

> 2026-07-08 · v1.3 · 원료: docs/DESIGN-WORKFLOW-GENERIC.md
> ※ 목적·근거 서술은 이 스펙 전용. SKILL.md에는 절차·규칙·게이트만 싣는다.

## 1. 목적

**1차 목적: 아름답고 완성도 높은 UI("이쁜 UI").**
브랜드 컨셉·일관성은 목적이 아니라 수단 — 제약이 일관성을 만들고 일관성이 세련됨을 만든다.
스킬은 품질의 바닥(floor)을 게이트로 보장하고 취향(ceiling)으로 수렴시킨다.
스타일 = 사용자가 고르는 입력 변수. 품질 축·프로세스 = 불변. 스택 고정 없음.

**Non-goals**: 완전 자동 생성 · 특정 스타일 레시피(→ `styles/` 플레이북) · 특정 프레임워크 코드 템플릿 · 웹 UI 외 매체(네이티브 앱·인쇄물 — v1 비범위)

## 2. 원인 모델 — 겨냥하는 4개 실패 층

| 층 | 실패 | 근거 |
|---|---|---|
| L1 모델 | 모드 붕괴 — 전형성 편향으로 중앙값(제네릭 폰트·보라 그라디언트·3카드)으로 회귀 | arXiv 2510.01171 |
| L2 프로세스 | 무발산 1샷 + 제약 비영속 → 수정마다 드리프트 | Double Diamond |
| L3 피드백 | 감각어("안 보여")를 문자적으로 받아 지각 임계값(JND) 아래 조정만 반복 | 지각심리학 + 사례연구 |
| L4 검증 | 모델은 자기 시각 출력을 평가하지 못함 | Anthropic 공식 |

**규율: 모든 워크플로우 요소는 4층 중 하나에 대응. 대응 없으면 불채택.**
(예외: Phase 2 골격 = 설계경제 — 저충실도에서 실패가 싸다)

## 3. 품질 4축 — floor/ceiling

| 축 | 성격 | 검사 |
|---|---|---|
| **심미·완성도 (1차 목적)** | floor+ceiling | 크래프트 대리 지표(타이포 스케일·간격 리듬·색 조화·위계·여백) + 스크린샷 순회 + 인간 판단 |
| 방향성 | floor | 계약 대조: 팔레트 밖 색 0건 · 계약 외 폰트 0건 · 안티리스트 위반 0건 |
| 비범함 | floor | 슬롭 안티리스트 검출 |
| UX 적절성 | floor | 대비 ≥4.5:1 · 탭 타깃 · reduced-motion · 키보드/JS-off · 성능 바이트 |

게이트는 바닥만 올린다. 천장 = 인간 피드백 루프(Phase 4).

## 4. 워크플로우 6단계

### Phase 0. 발산 (L1·L2)
- 진짜 다른 방향 2~4안 → AskUserQuestion(추천 1 + 프리뷰) → **사용자 선택**
- Verbalized Sampling: 5안+확률 생성, 꼬리(낮은 확률) 우선 검토
- **실물 레퍼런스 앵커**: 후보당 1개 필수. 사용자 제공 > 도메인 실물. 스타일 이름만인 후보 금지
- 효율: 심화 수집(2~3개)은 **선택된 방향만** Phase 1에서 — 탈락 후보에 딥마이닝 금지

### Phase 1. 계약 (L1·L2)
- 고정 항목: 형용사 3 · 팔레트(밖 금지) · 타이포 페어 · 모션 어휘 · 안티리스트
- 월드 사전(~10개)은 **조건부**: 서사형·브랜드 몰입형 스타일이면 필수, 미니멀·프로덕트 UI면 경량 모티프 2~3개로 대체
- 레퍼런스 이원 추출: 정성=비전, 정량=실제 CSS 값(눈대중 hex 금지) → 이후 **계약이 마스터**
- 계약 ↔ 코드 토큰 1:1

### Phase 2. 골격 (설계경제)
- IA·페이지 역할·씬 구성 확정 → 저충실도 확인 → 실데이터 밀도(더미 금지)

### Phase 3. 표면 (L1) — **1차 목적(심미)의 중심 단계**
- 계약 안에서만 고충실도. frontend-design 스킬 위임 우선(없으면 요약 규율 내장)
- 탈템플릿 패스: 템플릿 형식을 월드 사전의 실물 형식으로 재조판

### Phase 4. 지각 루프 (L3) — 반복 단위
```
① 감각어 번역(translation-log) → ② 갈림길이면 AskUserQuestion 2~4안+추천
→ ③ 계약 내 구현(위반 필요시 계약 개정 먼저) → ④ 검증: 눈+수치
→ ⑤ 레퍼런스와 나란히 비교 → ⑥ 작업 단위 커밋
```
- 같은 요청 반복 = **메커니즘 추가** (파라미터 조정 금지)
- "유지하면서" = 변화를 별도 레이어로 격리
- translation-log는 append-only 성장형 (시드는 n=1 출처 명시)
- 검증 스코프는 변경 반경에 비례 — **풀 게이트는 Phase 5·주요 마일스톤에서만** (반복마다 전수 검사 금지)

### Phase 5. 수렴 (L4)
- floor 게이트 전수 — 1건 실패 = 미완료
- critique(위임 가능)에서 **오탐/브랜드 의도 구분** — 실결함만 채택
- reduced-motion = 최종 연출 상태로 정지 · 성능 = 측정 먼저 · **되돌린 것 재적용 금지**
- 마감 시 이번 프로젝트의 신규 감각어→기법 사례를 translation-log에 증류(append)

### 단계별 산출물 (완료 검증 기준)

| 단계 | 산출물 |
|---|---|
| P0 | 방향 후보 문서(후보별 레퍼런스 1) + 사용자 선택 기록 |
| P1 | `DESIGN-CONTRACT.md` + 코드 토큰 파일 (1:1) |
| P2 | 구조 맵(IA·씬 목록) + 저충실도 확인 스크린샷 |
| P3 | 구현 + 씬별 스크린샷 |
| P4 | 단위 커밋(디자인 결정 1 = 커밋 1) + 검증 아티팩트 |
| P5 | 게이트 리포트(4축 통과표) + translation-log 신규 항목 |

## 5. 진입 분기

| 상황 | 진입점 |
|---|---|
| 신규 / 방향 없음 | Phase 0 |
| 기존 디자인 + 개선 | 계약 역추출 → Phase 4 |
| 마이크로 작업 | 계약 대조 + 검증만 |
| 리디자인 | Phase 0 (기존 계약 = 비교 기준) |

자동화 다이얼(one-shot/auto)은 검토 후 제외(2026-07-08 사용자 판정) — 재제안 금지.

## 6. 스킬 구조 · 외부 협업

```
~/.claude/skills/design-director/
├── SKILL.md                  # 지휘 + 분기 + 게이트 (절차·규칙만 — 취지·근거 서술 금지)
├── references/
│   ├── contract-template.md  # 계약 양식 (월드 사전·안티리스트 포함)
│   ├── translation-log.md    # 감각어 번역 로그 (시드 8건, append-only)
│   ├── quality-gates.md      # 4축 체크리스트 (floor/ceiling 구분)
│   └── principles.md         # 원칙·함정 + 검증 레시피 요점 (스크립트는 미포함)
└── styles/
    └── cinematic-scrolltelling.md   # 플레이북 1호
```

**작성 언어: 스킬 파일 전체 영어** (2026-07-08 사용자 지시). 예외 — description의 한글 트리거 키워드, translation-log의 한국어 감각어 발화 예문(영문 주석 병기).

### 발동 (트리거)

- description이 유일한 발동 채널 (시작 시 name+description만 로드됨). 3인칭·구체 키워드·약간 pushy(스킬은 과소 발동 경향).
- description 초안:
  > Use when a product needs its visual design built or rebuilt end-to-end — choosing a design direction or style, setting up a brand identity or design system, or running a multi-step design build with quality gates. Orchestrates direction candidates → design contract → structure → surface → feedback loop → convergence gates. Triggers: design direction, brand identity, redesign from scratch, 디자인 방향, 브랜드 디자인, 리디자인, 디자인 시스템 세팅. Not for single-element tweaks or backend-only tasks.
- **경합 규칙**: 단일 요소 수정·전술적 폴리시 = impeccable 직행. 방향 수립이 필요한 다단계 빌드 = design-director가 지휘하고 필요 단계에서 impeccable·frontend-design에 위임.

### 점진 공개 (토큰 효율)

- SKILL.md ≤ 150줄 — 파이프라인 골격 + 분기 + 게이트 요약만
- `references/`는 해당 단계 진입 시에만 로드: P1→contract-template · P4→translation-log · P5→quality-gates
- `styles/`는 선택된 플레이북 1개만 로드 · principles.md는 함정 의심 시에만

**협업 원칙: 스킬은 단독으로 완결된다(기본 경로만으로 전 단계 수행 가능).
외부 스킬·MCP는 선택적 강화 — 명확한 이점이 있는 조건에서만 사용하고, 없거나 실패해도 기본 경로로 진행.**

| 단계 | 기본 (단독 동작) | 선택적 강화 (사용 조건) |
|---|---|---|
| P0 시각 비교 | AskUserQuestion 프리뷰 | design-shotgun — 시안 다수를 시각 보드로 비교할 때 |
| P0 레퍼런스 수집 | WebFetch + 헤드리스 스크린샷 스크립트 | 브라우저 자동화 MCP — 동적 페이지·로그인 필요 시 |
| P1 정량 추출 | 레퍼런스 CSS 직접 fetch | Figma MCP — 원본이 Figma 파일일 때 |
| P3 표면 크래프트 | 핵심 규율 요약 내장 | frontend-design 스킬 — 설치돼 있으면 권장(검증된 자산) |
| P3 구현 문법 | 자체 지식 + 웹 검색 | context7 — 최신 API 확인이 필요할 때 |
| P4·P5 검증 | CDP 스크립트 (요점: principles.md) | 브라우저 자동화 MCP — CDP 직접 제어가 막힌 환경 |
| P5 ceiling critique | 스크린샷 순회 + 체크리스트 | impeccable critique — dual-agent 격리 검사가 필요할 때 |

## 7. 효과 검증

동일 브리프 스킬 on/off A/B 블라인드 + floor 통과율 비교. 지면 수정/폐기. 실사용 critique 점수 트렌드 추적.

## 8. 근거

- Anthropic frontend-design 스킬 — 1,300토큰 제약 문서로 블라인드 75% 승률 ([blog](https://claude.com/blog/improving-frontend-design-through-skills))
- Verbalized Sampling — 모드 붕괴 원인(전형성 편향) + 발산 처방, 다양성 1.6~2.1× ([arXiv](https://arxiv.org/abs/2510.01171))
- Double Diamond · Anthropic 스크린샷 루프 베스트 프랙티스
- 사례연구 revolve-records 28커밋 — 외부 근거와 교차 확인되는 요소만 채택
