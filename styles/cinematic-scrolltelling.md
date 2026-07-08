# Style playbook — cinematic scrolltelling

Use when the chosen direction is a narrative/immersive brand build with a long-scroll story landing. For this style the **world lexicon (contract §5) is required at full ~10-entry depth** — every scene draws from it.

## Structure

- The landing page is a narrative long-scroll of pinned scenes (S0…Sn); task pages (shop, detail, checkout) stay separate and calm.
- Each pinned scene: a sticky viewport inside a taller container — container height sets the scene's duration.

## The progress system (one variable, pure CSS math)

- JS does exactly one job: write scroll progress 0–1 into a CSS variable `--p` on the sticky scene (rAF-throttled). No other JS animation.
- All choreography derives in CSS. Per-item stagger via `--s` (start) / `--e` (end):
  `clamp((var(--p) - var(--s)) / (var(--e) - var(--s)), 0, 1)`
- Composite motions from clamp arithmetic — a pull-out-and-return wave: `clamp(up) − clamp(dn)`.
- Payoff: performance stays trivial, and reduced-motion is just "set `--p` to its final value."

## Background is composition

- Compose with off-screen giant lexicon objects, only partially visible — partial visibility creates scale.
- Give the background narrative flow with a two-object call-and-response (e.g. upper-right main ↔ lower-left answer).

## Design invariant, light variable

- Ambient always-on motion lives **only** in light layers (`mix-blend-mode: screen`) — tokens and shapes untouched, so "keep the design but make it move" stays satisfiable.
- Rotationally symmetric object? Rotating it reads as static. Sweep light across it (glint beam) instead.

## Scene endings

- The resting state after choreography must still tell the story: prefer asymmetric endings (one item left pulled out) over fully-aligned neatness — alignment erases the trace of action.
- Converge the final scene into conversion: the protagonist object gets a real name and a real link.

## De-template pass

- Any icon+title+description grid is re-typeset as an in-world physical form (e.g. a record's liner-note back cover carrying the same three points as a track list). Same information, in-world shape.

## Micro delights

- Only from lexicon physics (e.g. a record sliding out of its sleeve on hover; wheel roll where rotation = distance ÷ circumference).
- Intensity requests ("make it wilder"): stage in 2–3 steps, commit each — every stage is a rollback point and a user checkpoint.

## Accessibility states

- prefers-reduced-motion: freeze every scene at its final composed state (copy in end position, protagonist picked out) — never animations-off blankness.
- JS-off / noscript: content accessible; intros and loaders must not gate.

## Verification mapping (recipes in references/principles.md)

- Scroll-point captures at p ≈ 0.05 / 0.5 / 0.97 for every pinned scene.
- Pixel diff with central-third split — ambient motion must register centrally, not just in the periphery.
- rAF transform trace for any physics claim (roll, drop, spin).
- Mode emulation for the reduced-motion and JS-off gates.
