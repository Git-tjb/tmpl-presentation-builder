# Workspace: Presentation Builder

## Overview
A deck is built argument-first. The brief fixes the audience and what they must do afterwards; the ghost
deck fixes the storyline as full-sentence headlines; the mockup assigns each slide a role layout and labels
every block with its point, its form and its evidence status, which yields the gap list. Only then is
content filled, from cited sources only, and only then is brand applied.

## Stage Map
| Stage | Does | Reads | Writes |
| --- | --- | --- | --- |
| `01_brief-sources` | Turns the operator's brief into a structured brief and registers every source | `_config/brief.md`, `_config/sources/` | `stages/01_brief-sources/output/` |
| `02_ghost-deck` | Writes the storyline: one row per slide with role, headline and planned evidence | 01 output | `stages/02_ghost-deck/output/` |
| `03_mockup-gaps` | Assigns layouts, labels every block, renders a grey-box mockup, lists evidence gaps | 01 and 02 output | `stages/03_mockup-gaps/output/` |
| `04_fill` | Writes slide content from sources only, with superscript citations and source footers | 01 and 03 output | `stages/04_fill/output/` |
| `05_writing-check` | Removes vague and AI-sounding wording without touching facts or citations | 04 output | `stages/05_writing-check/output/` |
| `06_build` | Builds the branded deck file and checks it against the quality guidelines | 03 and 05 output, `_config/brand.md` | `stages/06_build/output/` |
| `07_retro` | Records what worked and what the contracts got wrong | All stage outputs | `stages/07_retro/output/` |

## Stage Discipline
Run one stage at a time. After a stage writes to its `output/`, stop. A human reviews or edits before the
next stage runs. Never write outside the current stage's `output/`.

**The evidence loop.** `03_mockup-gaps` usually ends with open gaps. The operator gathers what the gap list
asks for and adds it to `_config/sources/`, then reruns `01_brief-sources` (to register the new sources),
`02_ghost-deck` (headlines may change) and `03_mockup-gaps`. A rerun replaces that stage's output. Move to
`04_fill` when the gap list is empty, or when the operator accepts each remaining gap as a visible
placeholder.

**The citation rule holds at every stage.** No number, date, quote or factual claim is ever invented. See
`_config/citation-rule.md`.

## Filing
The final deck (`stages/06_build/output/`) and the source register (`stages/01_brief-sources/output/`)
are filed to the KB vault under the instance's project. Filing is human-triggered through the filing skill
(schema.md §13).

## Known Limits
- `06_build` names the deck file it must produce but not the tool that produces it; the first trial runs
  decide that, and the contract hardens afterwards.
- The five citation edge cases in `_config/citation-rule.md` are proposals the operator has not yet
  confirmed.
- Read-mode density defaults in `_config/quality-guidelines.md` are starting values with no published
  source.
