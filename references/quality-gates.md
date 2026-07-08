# Quality gates — 4 axes

Full run at **Phase 5 and major milestones only**; per-iteration verification scales with the change radius. One floor failure = the build is not done. Gates raise the floor; the ceiling belongs to the human loop.

## How to run

1. Screenshot every scene/page state — desktop + smallest supported viewport, motion on and off.
2. Run the automatable checks below against code + captures.
3. Fill the report table; attach evidence per row.
4. Triage: a detector hit that is documented brand intent (contract §6 anti-list scope or §8 amendment log) is dismissed as a false positive — record the dismissal. Do not let detectors flatten the brand.

## Axis 1 — Aesthetic craft (primary goal · floor + ceiling)

Floor (checkable):
- [ ] Every type size sits on the declared scale — no orphan px values
- [ ] Spacing values come from the spacing scale; section rhythm consistent
- [ ] Every color literal resolves to a contract token
- [ ] One dominant focal point per screen; hierarchy survives a 3-second squint test
- [ ] Whitespace: no crammed section; body measure ≤ ~75ch
- [ ] Screenshot walk: nothing broken, overlapping, clipped, or misaligned in any captured state

Ceiling (human): side-by-side with the reference anchor — does it hold up? Record the user's verdict.

## Axis 2 — Direction fidelity (floor)

- [ ] 0 colors outside the contract palette — grep all color literals; check computed styles for improvised alpha variants
- [ ] 0 font families outside the contract
- [ ] 0 anti-list violations (contract §6)
- [ ] World-lexicon audit (narrative styles): every visual device traces to a lexicon row

## Axis 3 — Distinctiveness (floor)

Slop anti-list — flag, then triage intent:
- [ ] No default purple-gradient hero / neon-glow-on-dark
- [ ] No icon+title+description card grid left un-retypeset
- [ ] No centered-hero-two-buttons + three-feature-cards default skeleton
- [ ] Font chosen by the direction, not by environment reflex (the "default font because it was there" tell)
- [ ] Interchangeability test: could this design be swapped onto an unrelated project without anyone noticing? If yes, the direction failed.

## Axis 4 — UX floor

- [ ] Text contrast ≥ 4.5:1 (≥ 3:1 for large display text) — measured, not judged
- [ ] Tap targets ≥ 44×44 CSS px on touch layouts
- [ ] prefers-reduced-motion: page freezes at the final composition state (idle pixel diff ≈ 0), content complete
- [ ] Keyboard: every interactive element reachable, focus visible
- [ ] JS disabled: content readable, no lock-out (intros/loaders must not gate)
- [ ] Performance: byte weight measured before/after any media-heavy phase; only measured culprits get optimized

## Report template

| Axis | Result | Evidence | Failures → action |
|---|---|---|---|
| 1 Aesthetic craft | pass / fail | captures | |
| 2 Direction fidelity | | greps + audit | |
| 3 Distinctiveness | | triage notes | |
| 4 UX floor | | measurements | |
