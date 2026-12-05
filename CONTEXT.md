# Workspace: Presentation Builder

## Overview
A deck is built argument-first. The brief fixes the audience and what they must do afterwards; the ghost
deck fixes the storyline as full-sentence headlines; the mockup assigns each slide a role layout and labels
every block with its point, its form and its evidence status, which yields the gap list. Only then is
content written, from cited sources only, and revised for the audience; only then is brand applied.

## Stage Map
| Stage | Does | Reads | Writes |
| --- | --- | --- | --- |
| `01_brief-sources` | Turns the operator's brief into a structured brief, registers every source, and settles the brand (existing package, operator's links, quick search, questions) | `_config/brief.md`, `_config/sources/`, `_config/brand/` | `stages/01_brief-sources/output/` |
| `02_ghost-deck` | Writes the storyline: one row per slide with role, headline and planned evidence | 01 output | `stages/02_ghost-deck/output/` |
| `03_mockup-gaps` | Assigns layouts, labels every block, renders a grey-box mockup, lists evidence gaps | 01 and 02 output | `stages/03_mockup-gaps/output/` |
| `04_write` | Writes slide content from sources only, with superscript citations and source footers, then revises it until it is clear for the audience and in the operator's style | 01 and 03 output, `_config/writing-style.md` | `stages/04_write/output/` |
| `05_build` | Builds the branded deck file, checks it against the quality guidelines, and saves a reusable brand package | 03 and 04 output, 01's `brand/` | `stages/05_build/output/` |
| `06_retro` | Records what worked and what the contracts got wrong | All stage outputs | `stages/06_retro/output/` |

## Stage Discipline
Run one stage at a time. After a stage writes to its `output/`, stop. A human reviews or edits before the
next stage runs. Never write outside the current stage's `output/`.

**The evidence loop.** `03_mockup-gaps` usually ends with open gaps. The operator gathers what the gap list
asks for and adds it to `_config/sources/`, then reruns `01_brief-sources` (to register the new sources),
`02_ghost-deck` (headlines may change) and `03_mockup-gaps`. A rerun replaces that stage's output. Move to
`04_write` when the gap list is empty, or when the operator accepts each remaining gap as a visible
placeholder.

**Brand reuse.** `05_build` saves `output/brand-package/`: the brand profile, its sources, its assets and how
the brand was applied. Copying its contents into a new instance's `_config/brand/` makes `01_brief-sources`
use it as it is, with no search and no questions.

**The citation rule holds at every stage.** No number, date, quote or factual claim is ever invented. See
`_config/citation-rule.md`.

## Filing
The final deck (`stages/05_build/output/`) and the source register (`stages/01_brief-sources/output/`)
are filed to the KB vault under the instance's project. Filing is human-triggered through the filing skill
(schema.md §13).

## Known Limits
- `05_build` names the deck file it must produce but not the tool that produces it; the first trial runs
  decide that, and the contract hardens afterwards.
- The five citation edge cases in `_config/citation-rule.md` are proposals the operator has not yet
  confirmed.
- Read-mode density defaults in `_config/quality-guidelines.md` are starting values with no published
  source.
