# Stage 04: Write

**Purpose:** Write the words and data for every block, from registered facts only, then revise until the
writing is clear for this audience and matches the operator's writing style. The citation rule is enforced
line by line: this is the stage where an invented number is most likely. The quality loop changes wording,
never facts.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../03_mockup-gaps/output/mockup.md` | slides, layouts, blocks and their fields |
| 4 | `../03_mockup-gaps/output/gaps.md` | which gaps were accepted as placeholders |
| 4 | `../01_brief-sources/output/source-register.md` | the only facts allowed, with titles and URLs |
| 4 | `../01_brief-sources/output/brief.md` | audience, their job afterwards, deck mode, the ask |
| 4 | `../01_brief-sources/output/brand/brand.md` | the brand's tone of voice section only |
| 3 | `../../_config/writing-style.md` | the operator's writing style and any style guide it names |
| 3 | `../../_config/citation-rule.md` | superscripts, footers, placeholders, edge cases |
| 3 | `../../_config/quality-guidelines.md` | Q5, Q6 and the specific-text section |
| 3 | `references/writing-check.md` | machine-sounding and vague wording, and how to fix it |

## Process

### Draft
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

### Quality loop
7. Review every headline, block text and speaker note against the quality bar below. Record each line
   that fails, with the criterion it fails.
8. Revise the failing lines. Leave chart data tables, footers and placeholders untouched. Where a fix needs
   a number or fact the content does not already have, do not add one: mark the line
   `[vague: needs ...]` and log it.
9. Review the revised lines again. Repeat until every line passes or is logged as an exception, at most
   three rounds. A line still failing after three rounds is logged with the reason.
10. Compare the final content with the draft: every number, superscript, footer line and placeholder must
    be identical. Record the result of that comparison in the log.

**The quality bar.** A line passes when:
- **This audience understands it on first read.** It uses the terms this audience uses; any term or
  acronym they may not know is defined or replaced. It needs no context the slide or the speaker does not
  give.
- **It tells this audience why it matters to them,** given the job the brief says they have afterwards.
- **It follows the brand's tone of voice and the operator's writing style** in
  `_config/writing-style.md`. Where they conflict, the operator's style wins; where the style and a
  default below conflict, the style wins. The citation rule always holds.
- **It is specific, contextual and consequential,** and a full claim (Q5, Q6, specific-text section).
- **It fits the deck mode:** short enough to take in at a glance when presented; complete enough to stand
  alone when read. Speaker notes are read aloud: sentences under about 20 words.
- **It has none of the tells** in `references/writing-check.md`, apart from the exceptions listed there.

## Outputs
| File | Destination |
| --- | --- |
| `deck-content.md` | `output/` (per slide: number, layout ID, headline, blocks, footer, speaker notes) |
| `write-log.md` | `output/` (open placeholders, flagged headlines, facts used that the mockup did not plan; per loop round: slide, line, criterion failed, before, after; lines still failing; the fact comparison result) |

## Verify
- [ ] Every digit in `deck-content.md` has a superscript or sits inside a placeholder
- [ ] Every superscript resolves to a footer line on the same slide, and every footer line to a register
      source whose excerpt supports the claim
- [ ] Every accepted gap is still a visible placeholder; no gap was closed without a new source
- [ ] Numbers, superscripts, footers and placeholders are identical between the draft and the final content
- [ ] No headline lost its claim; each is still a full sentence an audience could disagree with
- [ ] Every line passes the quality bar, or is logged with the reason it does not

## Human Check
Spot-check at least three figures against the register excerpts. Read a few slides as the audience would,
then read `write-log.md`: revert any revision that changed meaning or flattened the voice. If the same
style fix keeps coming up, add it to `_config/writing-style.md`. Edit in place before `05_build`.

## Common Failure Modes
- Filling a placeholder with a "typical" or "approximate" value.
- Citing a source for a claim its excerpt does not make.
- Writing generic benefit lines ("improves efficiency") where the source gave a specific number.
- Adding a fact during revision to make a line more specific.
- Writing for the author's vocabulary instead of the audience's.
