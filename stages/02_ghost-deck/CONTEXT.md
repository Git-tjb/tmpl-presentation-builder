# Stage 02: Ghost Deck

**Purpose:** Write the whole argument as headlines before any slide is designed. If the headlines alone do
not make the case, no amount of design will.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../01_brief-sources/output/brief.md` | audience, job, structure, ask |
| 4 | `../01_brief-sources/output/source-register.md` | which facts exist; use the fact table only |
| 3 | `../../_config/deck-types-and-structures.md` | the structure's default role sequence |
| 3 | `../../_config/slide-roles-and-layouts.md` | role definitions: what each headline must say (role tables only) |
| 3 | `../../_config/layouts/catalog.md` | the intent vocabulary and the archetype tags (not the archetype files) |
| 3 | `../../_config/quality-guidelines.md` | Q5 and the deck-level guidelines |
| 3 | `../../_config/citation-rule.md` | placeholders for unsourced figures |
| 4 | `../03_mockup-gaps/output/gaps.md` | on a loop rerun only: what was found and what is still missing |

## Process
1. Start from the structure's role sequence. Merge roles for a short deck; repeat Evidence once per
   supporting point. Put detail roles in an appendix section.
2. For each slide write one row: number, section (main or appendix A1, A2, ...), role, intent,
   full-sentence headline, planned evidence form, evidence status (have, partial, missing), fact IDs and
   archetype options.
3. Tag each slide's intent with one tag from the catalog's intent vocabulary: what the slide is there to
   do for the audience, read from its headline. Then list its archetype options by the catalog's matching
   rule: up to three IDs, best first, `intent only` where only the intent matched, or `none`.
4. A headline states a claim the audience could disagree with, in at most two lines. A figure in a headline
   is a fact ID from the register, or a `[figure needed: ...]` placeholder.
5. Put the ask in the executive summary and on the closing slide in the same words.
6. Below the table, list the headlines alone in order, and write one line on whether they make the whole
   argument.
7. On a loop rerun, rewrite or drop any headline the evidence does not support, and log the change. Never
   keep a headline by planning weaker evidence for it.

## Outputs
| File | Destination |
| --- | --- |
| `ghost-deck.md` | `output/` (table, headlines-only read, change log on reruns) |

## Verify
- [ ] Every headline is a full sentence and a claim; no topic labels ("Overview", "Next Steps")
- [ ] Every figure in a headline is a fact ID or a placeholder
- [ ] The headlines alone, in order, make the argument and end in the ask
- [ ] The order follows the decision or task, not the org chart or the source order
- [ ] Each main-deck slide has one role; appendix slides are labeled and referenced from the main deck
- [ ] Every slide has one intent from the vocabulary, and archetype options that follow the matching rule

## Human Check
Read only the headlines list. Would this audience, reading only these lines, know what to think and what
to do? Reorder, rewrite or cut in place before `03_mockup-gaps`. Slides with archetype options `none`
will get a new layout in `03_mockup-gaps`; change the intent if it is wrong.

## Common Failure Modes
- One slide per source document or per team instead of per point.
- An executive summary that lists topics instead of the answer and its reasons.
- Planning evidence the register does not have and marking it "have".
- Tagging the intent from the slide's topic instead of what the headline asks the audience to see or do.
