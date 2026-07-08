# design-director 스킬 — 설계 스펙

> 2026-07-08 · v1.1 · 원료: docs/DESIGN-WORKFLOW-GENERIC.md
> ※ 목적·근거 서술은 이 스펙 전용. SKILL.md에는 절차·규칙·게이트만 싣는다.

## 1. 목적

어떤 스타일이든 디자인 품질의 바닥(floor)을 보장하고 사용자 취향(ceiling)으로 수렴하는 프로세스 스킬.
스타일 = 사용자가 고르는 입력 변수. 품질 축·프로세스 = 불변. 스택 고정 없음.

**Non-goals**: 완전 자동 생성 · 특정 스타일 레시피(→ `styles/` 플레이북) · 특정 프레임워크 코드 템플릿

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
| 방향성 | floor | 계약 대조: 팔레트 밖 색 0건 · 계약 외 폰트 0건 · 안티리스트 위반 0건 |
| 비범함 | floor | 슬롭 안티리스트 검출 |
| UX 적절성 | floor | 대비 ≥4.5:1 · 탭 타깃 · reduced-motion · 키보드/JS-off · 성능 바이트 |
| 완성도 | floor+ceiling | 스크린샷 순회 + 크래프트 체크리스트 + 인간 판단 |

게이트는 바닥만 올린다. 천장 = 인간 피드백 루프(Phase 4).

## 4. 워크플로우 6단계

### Phase 0. 발산 (L1·L2)
- 진짜 다른 방향 2~4안 → AskUserQuestion(추천 1 + 프리뷰) → **사용자 선택**
- Verbalized Sampling: 5안+확률 생성, 꼬리(낮은 확률) 우선 검토
- **실물 레퍼런스 앵커**: 후보당 1~3개 필수. 사용자 제공 > 도메인 실물. 스타일 이름만인 후보 금지

### Phase 1. 계약 (L1·L2)
- 고정 항목: 형용사 3 · 팔레트(밖 금지) · 타이포 페어 · 모션 어휘 · **월드 사전 ~10개** · 안티리스트
- 레퍼런스 이원 추출: 정성=비전, 정량=실제 CSS 값(눈대중 hex 금지) → 이후 **계약이 마스터**
- 계약 ↔ 코드 토큰 1:1

### Phase 2. 골격 (설계경제)
- IA·페이지 역할·씬 구성 확정 → 저충실도 확인 → 실데이터 밀도(더미 금지)

### Phase 3. 표면 (L1)
- 계약+월드 사전 안에서만 고충실도. frontend-design 스킬 위임(없으면 요약 규율 내장)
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

### Phase 5. 수렴 (L4)
- floor 게이트 전수 — 1건 실패 = 미완료
- critique(위임 가능)에서 **오탐/브랜드 의도 구분** — 실결함만 채택
- reduced-motion = 최종 연출 상태로 정지 · 성능 = 측정 먼저 · **되돌린 것 재적용 금지**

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

**협업 원칙: 있으면 위임, 없으면 폴백. 발견은 런타임에(스킬 목록·ToolSearch).**

| 단계 | 있으면 사용 (스킬·MCP) | 없을 때 폴백 |
|---|---|---|
| P0 시각 비교 | design-shotgun | AskUserQuestion 프리뷰 |
| P0 레퍼런스 수집 | 브라우저 자동화 MCP(Playwright·chrome-devtools) 스크린샷 | WebFetch + 헤드리스 CDP 스크립트 |
| P1 정량 추출 | Figma MCP(디자인 파일) · 브라우저 MCP(계산된 CSS) | 레퍼런스 CSS 직접 fetch |
| P3 표면 크래프트 | frontend-design (Anthropic) | 요약 규율 내장 |
| P3 구현 문법 | context7 (라이브러리 최신 문서) | 웹 검색 |
| P4·P5 검증 | 브라우저 자동화 MCP 스크린샷·측정 | CDP 스크립트 (요점: principles.md) |
| P5 ceiling critique | impeccable critique | 스크린샷 순회 + 체크리스트 |

## 7. 효과 검증

동일 브리프 스킬 on/off A/B 블라인드 + floor 통과율 비교. 지면 수정/폐기. 실사용 critique 점수 트렌드 추적.

## 8. 근거

- Anthropic frontend-design 스킬 — 1,300토큰 제약 문서로 블라인드 75% 승률 ([blog](https://claude.com/blog/improving-frontend-design-through-skills))
- Verbalized Sampling — 모드 붕괴 원인(전형성 편향) + 발산 처방, 다양성 1.6~2.1× ([arXiv](https://arxiv.org/abs/2510.01171))
- Double Diamond · Anthropic 스크린샷 루프 베스트 프랙티스
- 사례연구 revolve-records 28커밋 — 외부 근거와 교차 확인되는 요소만 채택
