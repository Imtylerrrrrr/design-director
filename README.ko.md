[English](./README.md) · **한국어**

# 🎬 design-director

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-97CA00?style=for-the-badge&labelColor=3C3C3C" alt="License: MIT"></a>&nbsp;
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/SKILL-CLAUDE_CODE-D97757?style=for-the-badge&labelColor=3C3C3C" alt="Claude Code skill"></a>
</p>

**디자인을 진짜 '디자인'으로.** UI 빌드를 처음부터 끝까지 지휘하는 Claude Code 스킬 — **당신이 고르는** 방향 후보, 드리프트를 막는 디자인 계약, "화려하게 해줘"를 메커니즘으로 번역하는 피드백 루프, 슬롭을 통과시키지 않는 품질 게이트.

## 왜

코딩 에이전트에게 "예쁘게 디자인해줘"라고 하면 네 가지 실패가 겹칩니다:

1. **모드 붕괴** — 모델은 통계적 중앙값으로 회귀합니다. 베이스라인 테스트에서 서로 무관한 두 브리프(망원경 브랜드, 커피 로스터리)가 *같은 하우스 스타일*(같은 폰트, 같은 내비 높이, 같은 다크+웜 악센트)로 수렴했습니다 ([증거](docs/testing/2026-07-08-red-baseline.md)).
2. **무발산** — 해석 하나로 즉시 빌드. 정작 당신이 골랐을 방향은 보지도 못하고, 고정된 기준이 없으니 수정할 때마다 드리프트가 쌓입니다.
3. **감각어 오역** — "생각보다 안 보여"에 지각 임계값 아래의 +2px 미세조정으로 세 번 연속 대응합니다.
4. **자기 검증 불능** — 모델은 코드만 보고 자기 시각 결과물을 판단하지 못합니다.

스타일 가이드나 크래프트 스킬은 이 넷을 못 고칩니다 — 이미 붕괴된 방향 *안에서* 렌더링 품질만 올릴 뿐입니다. 이 스킬은 네 실패를 직접 겨냥하고, **스타일을 모델의 디폴트가 아니라 당신의 입력**으로 되돌립니다.

## 동작 방식

| 단계 | 일어나는 일 | 당신이 받는 것 |
|---|---|---|
| 0 · 발산 | 확률 추정 붙은 스케치 5안, 중앙값은 함정으로 표시. 진짜 다른 방향 2~4안, 각각 **실물 레퍼런스** 앵커 | 추천이 표시된 선택지 |
| 1 · 계약 | 팔레트/타이포/모션 어휘/금지 목록을 닫힌 집합으로 고정 — 레퍼런스의 실제 CSS에서 추출 | `DESIGN-CONTRACT.md` + 코드 토큰 1:1 |
| 2 · 골격 | IA·씬 목록·저충실도 확인·실데이터 밀도 | 싸게 거부권을 행사할 수 있는 구조 |
| 3 · 표면 | 계약 안에서만 고충실도. 템플릿형 섹션은 그 디자인의 세계관 형식으로 재조판 | 진짜 예쁜 UI |
| 4 · 지각 루프 | 피드백을 번역 로그로 진단 (같은 요청 반복 ⇒ 같은 노브가 아니라 새 메커니즘). 디자인 결정 1개 = 커밋 1개 | 체감되는 수정, 드리프트 없음 |
| 5 · 수렴 | 4축 floor 게이트: 크래프트 · 계약 준수 · 비범함 · UX(대비·reduced-motion·키보드·바이트) | 게이트 리포트 — 1건 실패 = 미완료 |

관통하는 철칙: 방향을 원샷으로 정하지 않는다 · 계약 밖은 계약 개정 먼저 · 스크린샷 없이 "완료" 선언 금지 · 사용자가 되돌린 것은 다시 넣지 않는다.

## 설치

```bash
git clone https://github.com/Imtylerrrrrr/design-director ~/.claude/skills/design-director
```

레포 루트가 곧 스킬 루트 — 복사 단계가 없습니다. 개인 스킬이 활성화된 Claude Code가 필요합니다.

## 사용

이렇게 말하면 됩니다:

> "제품 비주얼 디자인 세팅하자 — 방향부터 정하자."
> "이 랜딩 페이지 처음부터 리디자인해줘."
> "디자인 방향부터 잡아줘" / "브랜드 느낌 나게 예쁘게 만들어줘"

Claude가 Phase 0으로 진입해 방향 후보 2~4안을 내고 멈춥니다 — 선택은 당신 몫입니다. 단일 요소 수정("이 버튼 hover만 다듬어줘")은 의도적으로 발동하지 **않습니다** — 그런 건 [impeccable](https://github.com/pbakaus/impeccable) 같은 전술 폴리시 도구로 라우팅됩니다.

구성:

```
design-director/
├── SKILL.md                          # 파이프라인·철칙·게이트 — 발동 시 로드
├── references/                       # 단계별 로드 (한꺼번에 로드하지 않음)
│   ├── contract-template.md          #   P1 · DESIGN-CONTRACT 마스터 양식
│   ├── translation-log.md            #   P4 · 감각어→메커니즘 번역 로그 (append-only)
│   ├── quality-gates.md              #   P5 · 4축 floor 체크리스트
│   └── principles.md                 #   크래프트 규칙 · 함정 · 헤드리스 검증 레시피
└── styles/
    └── cinematic-scrolltelling.md    # 스타일 플레이북 1호 (핀 씬 + 순수 CSS 스크롤 수학)
```

외부 도구(Figma MCP·브라우저 자동화·다른 디자인 스킬)는 **조건이 맞을 때만 쓰는 선택적 강화이지 의존성이 아닙니다** — 모든 단계는 단독으로 완결됩니다.

## 만든 방식

[스킬 작성 규율](https://github.com/obra/superpowers)에 따라 테스트 주도로 만들었습니다. 스킬 없는 베이스라인 에이전트들은 무관한 도메인 두 곳에서 같은 하우스 스타일을 원샷으로 지었습니다 — 방향 후보도, 사용자 선택도, 계약도 없이 ([RED](docs/testing/2026-07-08-red-baseline.md)). 스킬을 주입하자 같은 브리프에서 Phase 0에 멈춰 중앙값을 명시적으로 기각("다크+앰버 하우스 디폴트, 확률 ~25% — 함정")하고, 라이브 확인된 레퍼런스가 붙은 진짜 다른 방향 3~4안을 반환했습니다 ([GREEN](docs/testing/2026-07-08-green-verification.md), 시나리오 3/3 + 발동 라우팅 6/6).

파이프라인 자체는 실제 28커밋 빌드 회고에서 증류해 외부 근거 — [Verbalized Sampling](https://arxiv.org/abs/2510.01171)(모드 붕괴 원인과 발산 처방), Anthropic [frontend-design 스킬](https://claude.com/blog/improving-frontend-design-through-skills) 성과 — 와 교차 검증했습니다. 설계 이력과 스펙은 [`docs/`](docs/)에.

## 라이선스

MIT — [LICENSE](./LICENSE) 참조.
