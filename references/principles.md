# Principles · pitfalls · verification recipes

Load when: entering Phase 3 without the frontend-design skill, when a pitfall is suspected, or when setting up verification.

## Design principles

1. **Build the world lexicon first.** List ~10 physical objects/actions of the domain; every UI element, motion, and copy line draws only from that list. An effect with no lexicon entry — however pretty — is rejected. This is the root of "doesn't look AI-made" consistency.
2. **The background is composition, not decoration.** Design gaze flow and narrative into it (e.g. two objects in call-and-response). An off-screen giant object, partially visible, creates scale.
3. **Design invariant, light variable.** Always-on motion lives only in light layers (`mix-blend-mode: screen`). Tokens and shapes stay untouched, so "keep it while making it move" stays satisfiable.
4. **A rotationally symmetric object shows no rotation. Rotate the light across it instead** (glint beam), not the object.
5. **Scroll choreography is continuous math, not state flips.** One progress variable, per-item stagger and `clamp` derivations; a wave = `clamp(up) − clamp(dn)`. JS supplies progress only; all motion is CSS → performance and reduced-motion stay simple.
6. **Endings converge into conversion.** Give the narrative's protagonist object a real name and a real link — an anonymous hero keeps a pretty scene from becoming a user path.
7. **De-template.** Template-shaped sections (icon+title+text cards) get re-typeset as in-world physical forms — same information, in-world shape.
8. **Accessibility states are designed too.** reduced-motion = frozen at the final composed state, not animations-off. noscript/JS-off must not lock content away.
9. **Stage intensity requests and commit per stage.** Each stage is a rollback point and a user checkpoint.
10. **Never optimize without measuring.** Catch the measured culprit, not the suspected one.

## Surface-craft rules (Phase 3 fallback when frontend-design is absent)

- Commit to a typographic scale and a spacing scale; every value comes from them.
- One accent color, used sparingly; no pure `#000`/`#fff`; elevations derive from the palette.
- Display type gets deliberate treatment (weight, tracking, case); body type gets measure and rhythm.
- Imagery gets one consistent treatment declared in the contract (mask/filter/duotone/overlay) — never raw-pasted pixels.
- Real data at real volume; empty states designed, not left over.
- Every interactive element has hover/focus/active states drawn from the motion vocabulary.

## Pitfalls (earned the hard way)

1. **Responsive image `sizes` follows the enlargement axis, not display width.** With extreme-ratio `object-fit: cover` crops, the larger axis drives scaling — a narrow width value renders blurry.
2. **Rotational symmetry hides rotation.** Don't spend hours spinning concentric rings (see principle 4).
3. **"Measured motion" ≠ "perceived motion."** Hundreds of thousands of changed pixels mean nothing if they all sit in a corner. Split-measure the central third from the start.
4. **The ending state needs narrative too.** If everything ends aligned, the trace of action disappears — prefer asymmetric endings (one item left picked out).
5. **Freeze the code during critique.** Editing while an audit walks the live site contaminates its measurements.
6. **What the user reverted stays reverted** — even if a detector re-flags it. Re-proposing requires an explicit question.
7. **Save verification scripts as scratch files and reuse them.** Inline shell strings die on the first apostrophe.

## Verification recipes (headless Chrome + CDP)

Setup: fresh debug port + fresh `user-data-dir` per run. Create a tab via `PUT /json/new?url`, drive it over WebSocket. A new tab = fresh sessionStorage — useful for intro/loader tests.

| Recipe | Purpose | Key point |
|---|---|---|
| Scroll-point capture | Verify pinned-scene choreography | From the section's `offsetTop` and height: `scrollTo(top + (h − vh) × p)` to hit p = 0.05 / 0.5 / 0.97 exactly |
| Pixel diff | Prove "it actually moves" | 2–3 frames of the same view (~2.5s apart), image diff. Measure **total change AND the central third separately** — catches periphery-only motion |
| rAF transform trace | Verify motion physics | In-page `requestAnimationFrame` sampling of the target's DOMMatrix (x, rotation) over time; covers what capture latency misses |
| Network byte audit | Performance before/after | `Network.enable` → sum image `encodedDataLength` from responses, under viewport + DPR emulation |
| Mode emulation | Accessibility fallbacks | `Emulation.setEmulatedMedia` (prefers-reduced-motion) → idle diff ≈ 0; `Emulation.setScriptExecutionDisabled` → content reachable |
| Element probe | Interaction guarantees | `getBoundingClientRect`: links inside viewport, tap-size adequate |
| Visual final pass | What numbers can't see | Large diffs can still be "design collapsed" — always numbers **and** eyes |

Caveat: headless captures land later than commanded (~600ms). Verify timing-sensitive motion with the rAF trace, not captures.
