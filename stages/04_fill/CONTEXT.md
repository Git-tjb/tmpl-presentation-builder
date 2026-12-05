# Stage 04: Fill

**Purpose:** Write the words and data for every block, from registered facts only. This is the stage
where an invented number is most likely, so the citation rule is enforced line by line.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../03_mockup-gaps/output/mockup.md` | slides, layouts, blocks and their fields |
| 4 | `../03_mockup-gaps/output/gaps.md` | which gaps were accepted as placeholders |
| 4 | `../01_brief-sources/output/source-register.md` | the only facts allowed, with titles and URLs |
| 4 | `../01_brief-sources/output/brief.md` | audience, deck mode, the ask |
| 3 | `../../_config/citation-rule.md` | superscripts, footers, placeholders, edge cases |
| 3 | `../../_config/quality-guidelines.md` | Q5, Q6 and the specific-text section |

## Process
1. Work slide by slide, block by block, in the order of `mockup.md`. Keep each headline as approved unless a
   fact contradicts it; then flag it, do not rewrite the argument.
2. Write each block's content in its planned form. For a chart or table give the data as a small table
   (labels, values, units, period), each value with its fact ID. For a diagram give elements, types,
   one-line responsibilities and labeled connections.
3. Every number, date, name or factual claim gets a superscript `[n]` that maps to a footer line on that
   slide. Numbering restarts per slide; one source reused on a slide keeps its number.
4. Write the slide footer: `n Document Title (URL)` from the register, with date or page when needed.
5. Anything without a fact row stays `[figure needed: what, from where]`. Derived numbers cite their
   inputs and show the calculation in the speaker notes.
6. Write speaker notes per slide: what to say beyond the slide, any rounding or calculation, and why a
   quality default was broken if it was.
7. Write `fill-log.md`: placeholders still open, flagged headlines, and any fact used that the mockup did
   not plan.

## Outputs
| File | Destination |
| --- | --- |
| `deck-content.md` | `output/` (per slide: number, layout ID, headline, blocks, footer, speaker notes) |
| `fill-log.md` | `output/` |

## Verify
- [ ] Every digit in `deck-content.md` has a superscript or sits inside a placeholder
- [ ] Every superscript resolves to a footer line on the same slide, and every footer line to a register
      source whose excerpt supports the claim
- [ ] Every accepted gap is still a visible placeholder; no gap was closed without a new source
- [ ] Each bullet is a full claim with a subject, an action and a number or consequence

## Human Check
Spot-check at least three figures against the register excerpts, and read `fill-log.md`. Edit in place
before `05_writing-check`.

## Common Failure Modes
- Filling a placeholder with a "typical" or "approximate" value.
- Citing a source for a claim its excerpt does not make.
- Writing generic benefit lines ("improves efficiency") where the source gave a specific number.
