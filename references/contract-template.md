# DESIGN-CONTRACT template

Copy the template below into the project as `DESIGN-CONTRACT.md` at Phase 1.

The contract is the **master document**: after extraction, code conforms to the contract — not to the reference, not to taste-of-the-moment. Nothing outside its closed sets enters the code. To use something outside: amend the contract first (§8), then implement.

Extraction is dual: qualitative by eye (what the reference *feels* like), quantitative from the reference's actual CSS/computed values (what it *is*). Never eyeball a hex.

---

```markdown
# DESIGN-CONTRACT — <project>

> Direction: <name> · chosen <date> · reference anchors: <links/paths>
> Status: MASTER — code tokens mirror §7 1:1. Changes go through §8.

## 1. Direction in 3 adjectives

<adj1> · <adj2> · <adj3>

Every judgment call reduces to: "does this read as <adj1>, <adj2>, <adj3>?"

## 2. Palette (closed set)

| Role | Token | Value | Source |
|---|---|---|---|
| background | `--bg` | #… | <reference CSS / brand doc> |
| surface (elevated) | `--surface` | #… | |
| text primary | `--text` | #… | |
| text secondary | `--text-2` | #… | |
| accent | `--accent` | #… | |
| ink on accent | `--accent-ink` | #… | |
| hairline | `--line` | rgba(…) | |

Rules: no color outside this table — alpha/derived variants are declared here too, not improvised inline. Record the extraction source per value.

## 3. Typography

| Slot | Family | Weights | Rules |
|---|---|---|---|
| display | | | tracking · case · max size |
| body | | | line-height · measure (≤ ~75ch) |
| mono / numeric | | | where used (prices, specs, codes) |

No family outside this table. Language-specific rules (e.g. Korean `word-break: keep-all`) declared here.

## 4. Motion vocabulary

- Allowed moves: <e.g. scroll-progress-derived transforms · light-layer drift · hover physics>
- Easing / duration ranges: <…>
- Forbidden: <e.g. bounce-ins · autoplaying carousels · parallax on body text>
- reduced-motion state: freeze at final composition (mandatory).

## 5. World lexicon ◇ conditional

Narrative/immersive style → REQUIRED, ~10 entries. Minimal/product UI → 2–3 motifs suffice.

| # | Physical object / action in the domain | Usable as |
|---|---|---|
| 1 | <thing> | background composition / hover / transition / copy |

Every visual device must trace to a row here. A pretty effect with no lexicon entry is rejected.

## 6. Anti-list (banned in this project)

- Colors/fonts outside §2–§3 (hard gate)
- <slop patterns this direction must avoid — e.g. purple-gradient hero, icon-card 3-grid>
- <everything the user reverted — never re-apply>

## 7. Token mapping (contract ↔ code, 1:1)

| Contract entry | Code token | File |
|---|---|---|
| §2 `--bg` | <e.g. `--color-bg` / theme key> | <path> |

## 8. Amendment log (append-only)

| Date | Change | Why | Requested by |
|---|---|---|---|
```
