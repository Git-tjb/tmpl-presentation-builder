# Stage 03: Mockup and Gap List

**Purpose:** Give every slide a layout and every block a job, so the operator can see the deck's shape and
exactly which evidence is still missing. The gap list is the main output: it tells the operator what to
go and get.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../02_ghost-deck/output/ghost-deck.md` | slides, roles, headlines, planned evidence |
| 4 | `../01_brief-sources/output/source-register.md` | fact IDs and what each source covers |
| 4 | `../01_brief-sources/output/brief.md` | deck mode and audience |
| 3 | `../../_config/layouts/catalog.md` | what each archetype is for, to choose among a slide's options |
| 3 | `../../_config/slide-roles-and-layouts.md` | layouts and their blocks |
| 3 | `../../_config/layouts/` | the archetype frame for each layout used: the starting point of each `mockup.html` frame |
| 3 | `../../_config/diagram-standards.md` | for every diagram block |
| 3 | `../../_config/quality-guidelines.md` | Q1 to Q4 and D4 for density |
| 3 | `references/mockup-html.md` | how to draw the grey-box mockup |
| 3 | `references/gap-list-template.md` | the shape of `gaps.md` |

## Process
1. For each slide pick its layout from the ghost deck's archetype options, using each option's "use
   when" and the comparison the headline makes; choose the chart or table form from that comparison. Pick
   outside the options only with a reason, recorded in `mockup.md`. A slide with options `none`, or that no
   option fits, gets a layout not in the library: mark it `new layout` in `mockup.md`.
2. For each block write its five fields: label, point, form, evidence status (have, partial, missing) and
   source (fact IDs, or the likely source when missing).
3. Apply the density check for the deck mode. A slide over the limit is split, or its detail moves to an
   appendix slide with a label the main slide points to.
4. Draw `mockup.html` per the reference: for each slide, copy the frame of its layout's archetype from
   `_config/layouts/` and fill it in with that slide's headline and blocks, five fields each. Draw a
   `new layout` slide from scratch in the same style.
5. Write `gaps.md`: one row per partial or missing block, phrased as a request the operator can act on.
   Group requests that one source would answer.
6. Record any headline this stage shows to be unsupportable in the gap list's "Headline at risk" column.
   Do not rewrite headlines here; that is `02_ghost-deck`'s job on the loop rerun.

## Outputs
| File | Destination |
| --- | --- |
| `mockup.md` | `output/` (per slide: layout ID, headline, blocks with five fields) |
| `mockup.html` | `output/` (one self-contained file, grey boxes, no external links) |
| `gaps.md` | `output/` |

## Verify
- [ ] Every block has all five fields; no block has status "have" without fact IDs
- [ ] Every frame starts from its layout's archetype, or its slide is marked `new layout`
- [ ] Every partial or missing block appears in `gaps.md`, and every gap row points to a slide and block
- [ ] Every diagram block names its zoom level and elements, within the diagram standards
- [ ] No main-deck slide exceeds the density default for the deck mode, or the exception is noted

## Human Check
Open `mockup.html` and read `gaps.md`. Then choose one:
- **Gather and loop:** add what the gap list asks for to `../../_config/sources/`, then rerun `01`, `02`
  and `03`.
- **Accept and fill:** mark each remaining gap "accept as placeholder" in `gaps.md`, then run `04_write`.

## Common Failure Modes
- Choosing a layout for looks rather than for the role.
- Vague gap requests ("need more data") that the operator cannot act on.
- Equal-sized card grids for points of unequal weight.
