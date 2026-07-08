**English** · [한국어](./README.ko.md)

# 🎬 design-director

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-97CA00?style=for-the-badge&labelColor=3C3C3C" alt="License: MIT"></a>&nbsp;
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/SKILL-CLAUDE_CODE-D97757?style=for-the-badge&labelColor=3C3C3C" alt="Claude Code skill"></a>
</p>

**Make your design actually *designed*.** A Claude Code skill that directs a UI build end-to-end: direction candidates **you** choose from, a design contract that stops drift, a feedback loop that translates "make it pop" into mechanisms, and quality gates that won't pass slop.

## Why

Ask a coding agent to "design something pretty" and four failures stack up:

1. **Mode collapse** — models regress to their statistical median. In our baseline test, two unrelated briefs (a telescope brand, a coffee roastery) produced the *same house style*: same font, same nav height, same dark-plus-warm-accent scheme ([evidence](docs/testing/2026-07-08-red-baseline.md)).
2. **No divergence** — one interpretation, built immediately. You never see the direction you'd actually have picked, and every later edit drifts because nothing pins the design down.
3. **Sensory feedback mistranslated** — "I can barely see it" gets answered with a +2px tweak below the perception threshold, three times in a row.
4. **No self-verification** — a model cannot judge its own visual output from code alone.

Style guides and craft skills fix none of these: they raise rendering quality *inside* whatever direction the model already collapsed to. This skill attacks the four failures directly — and treats **style as your input, not the model's default**.

## How it works

| Phase | What happens | You get |
|---|---|---|
| 0 · Diverge | 5 sketches with probability estimates, median flagged as the trap; 2–4 genuinely different directions, each anchored to a **real reference** | a choice, with a recommendation |
| 1 · Contract | palette / type / motion vocabulary / anti-list fixed as closed sets, extracted from the reference's actual CSS | `DESIGN-CONTRACT.md`, mirrored 1:1 into code tokens |
| 2 · Skeleton | IA, scene list, low-fidelity check, real-density data | structure you can veto cheaply |
| 3 · Surface | high fidelity strictly inside the contract; template-shaped sections re-typeset into the design's world | the actual pretty UI |
| 4 · Perception loop | your feedback diagnosed via a translation log (repeated request ⇒ new mechanism, never the same knob); one design decision = one commit | edits that land, no drift |
| 5 · Converge | 4-axis floor gates: craft · contract fidelity · distinctiveness · UX (contrast, reduced-motion, keyboard, bytes) | a gate report; one failure = not done |

Iron rules along the way: never one-shot a direction · nothing outside the contract without amending it first · screenshot before any "done" claim · never re-apply what you reverted.

## Install

```bash
git clone https://github.com/Imtylerrrrrr/design-director ~/.claude/skills/design-director
```

The repo root is the skill root — no copy step. Requires Claude Code with personal skills enabled.

## Use

Say things like:

> "Set up the visual design for my product — let's pick a direction first."
> "Redesign this landing page from scratch."
> "디자인 방향부터 잡아줘" / "브랜드 느낌 나게 예쁘게 만들어줘"

Claude enters Phase 0 and stops with 2–4 direction candidates for you to pick. Single-element tweaks ("fix this button's hover") deliberately do **not** trigger it — those route to tactical-polish tools like [impeccable](https://github.com/pbakaus/impeccable).

What's in the box:

```
design-director/
├── SKILL.md                          # pipeline, iron rules, gates — loaded on trigger
├── references/                       # loaded per-phase, not upfront
│   ├── contract-template.md          #   P1 · the DESIGN-CONTRACT master template
│   ├── translation-log.md            #   P4 · sensory-feedback → mechanism log (append-only)
│   ├── quality-gates.md              #   P5 · 4-axis floor checklist
│   └── principles.md                 #   craft rules · pitfalls · headless verification recipes
└── styles/
    └── cinematic-scrolltelling.md    # style playbook #1 (pinned scenes, pure-CSS scroll math)
```

External tools (Figma MCP, browser automation, other design skills) are **optional upgrades with explicit conditions — never dependencies**; every phase completes standalone.

## How it was built

Test-driven, per the [skill-writing discipline](https://github.com/obra/superpowers). Baseline agents *without* the skill one-shot the same house style across unrelated domains — no direction candidates, no user choice, no contract ([RED](docs/testing/2026-07-08-red-baseline.md)). With the skill injected, the same briefs stopped at Phase 0, explicitly rejected the median ("dark + amber house default, ~25% probability — trap") and returned 3–4 genuinely different directions with live-verified references ([GREEN](docs/testing/2026-07-08-green-verification.md), 3/3 scenarios + 6/6 trigger-routing).

The pipeline itself is distilled from a 28-commit real build retrospective, cross-checked against external evidence — [Verbalized Sampling](https://arxiv.org/abs/2510.01171) (mode collapse and its divergence remedy) and Anthropic's [frontend-design skill](https://claude.com/blog/improving-frontend-design-through-skills) results. Design history and spec in [`docs/`](docs/) (Korean).

## License

MIT — see [LICENSE](./LICENSE).
