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
| 3 | `../../_config/quality-guidelines.md` | Q5 and the deck-level guidelines |
| 3 | `../../_config/citation-rule.md` | placeholders for unsourced figures |
| 4 | `../03_mockup-gaps/output/gaps.md` | on a loop rerun only: what was found and what is still missing |

## Process
1. Start from the structure's role sequence. Merge roles for a short deck; repeat Evidence once per
   supporting point. Put detail roles in an appendix section.
2. For each slide write one row: number, section (main or appendix A1, A2, ...), role, full-sentence
   headline, planned evidence form, evidence status (have, partial, missing) and fact IDs.
3. A headline states a claim the audience could disagree with, in at most two lines. A figure in a headline
   is a fact ID from the register, or a `[figure needed: ...]` placeholder.
4. Put the ask in the executive summary and on the closing slide in the same words.
5. Below the table, list the headlines alone in order, and write one line on whether they make the whole
   argument.
6. On a loop rerun, rewrite or drop any headline the evidence does not support, and log the change. Never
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

## Human Check
Read only the headlines list. Would this audience, reading only these lines, know what to think and what
to do? Reorder, rewrite or cut in place before `03_mockup-gaps`.

## Common Failure Modes
- One slide per source document or per team instead of per point.
- An executive summary that lists topics instead of the answer and its reasons.
- Planning evidence the register does not have and marking it "have".
