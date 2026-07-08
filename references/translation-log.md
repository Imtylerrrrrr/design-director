# Sensory-feedback translation log

Append-only; grows across projects. Seed rows are **n=1 provenance** (a vinyl-record-shop build, 2026-07): treat them as hypotheses that earn confidence through reuse. Never delete a row — annotate it.

## How to use (Phase 4, step ①)

1. Match the user's words against **Pattern**. Diagnose the underlying problem — never implement the words literally.
2. Two plausible diagnoses → AskUserQuestion with one option per diagnosis.
3. A new sensory phrase translated successfully → append a row at Phase 5 close-out (date + project + outcome).

## Log

| # | Pattern (user's words) | Diagnosis | Mechanism that worked | Provenance |
|---|---|---|---|---|
| 1 | "배경이 애매해" — *the background feels vague* | Motif absence: tone without narrative | Off-screen giant domain object, only partially visible — the background becomes composition, not decoration | n=1 seed |
| 2 | Positive sensory — "느낌 좋아", "그 느낌 매우 좋아" (*love that feel*) | Direction approved | Deepen the same axis without re-asking; stage the intensification, commit per stage | n=1 seed |
| 3 | "쌩 이미지 느낌, 괴리감" — *raw pasted-image feel, out of place* | Materiality absence: pixels live outside the world | Physicality overlay from the world lexicon: border, texture, print gloss | n=1 seed |
| 4 | "이팩트가 부족해" — *the effect is lacking* | Missing motion-perception cues | Directional supporting graphics (e.g. speed lines), not "more of the same effect" | n=1 seed |
| 5 | "~하는 감성으로" — *with the feel of doing X* | Physics-metaphor request | Model the real action's physics as math (e.g. wheel: rotation = distance ÷ circumference) | n=1 seed |
| 6 | "생각보다 안 보여" — *I can barely see it* | Motion exists only in the periphery | Move motion into the central third of the viewport + amplify; verify with center-split pixel diff | n=1 seed |
| 7 | Same request repeated verbatim | Previous fix landed below the just-noticeable difference | Add a **new mechanism**; never re-tune the same parameter | n=1 seed |
| 8 | "지금 디자인 유지하면서 …" — *keep the current design, but…* | Invariance constraint declared | Isolate the change in a separate layer (light / blend mode); tokens and shapes untouched | n=1 seed |

## Appended cases

<!-- YYYY-MM-DD · project · pattern · diagnosis · mechanism · outcome -->
