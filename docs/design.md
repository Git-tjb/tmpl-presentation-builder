---
component: tmpl-presentation-builder
kind: template
version: 0.0.0
---
# Presentation Builder Template Design

## 1. Purpose and Scope
A workflow template for building one executive information deck argument-first: brief and sources, ghost
deck, mockup with gap list (looped until the evidence is in), fill from sources only, writing check, and
the branded build. It is a `pipeline` with a human gate at every stage boundary (`trigger: manual`).

In scope: decision, status, technical review and briefing decks, mixed decks such as monthly reviews, and
technical explanation slides (current versus target, deployment scenarios, functional architecture,
function explainers, implementation differences, appendix detail). Out of scope for now: keynote, brand
and launch decks; persuasion and training decks are supported by the structures but not tuned.

The content basis is the operator's doc "Presentation types and narrative structures"
(https://claude.ai/artifact/WXp82AvkN1YvwSwbkgJweP) and the layout canvas "Executive slide layout
wireframes" (https://claude.ai/artifact/1QzXyMASeDAkf11BDLyQgq).

## 2. Interfaces
| ID | Interface | Implements or consumes |
| --- | --- | --- |
| I-2 | `status.yml` | implements `schema.md` section 7 |
| I-3 | Instance and template shape | implements `schema.md` sections 4 to 6 |
| I-4 | Gate rule, with the 01-03 evidence loop | implements `schema.md` section 8 |
| I-5 | `setup/starter-files.yml` (optional brief) | implements `schema.md` section 10; consumed by `New-Workspace` |
| I-6 | Archive, retro and filing | consumed by `Close-Instance` (`schema.md` section 13) |

## 3. Inventory
| Path | What it is |
| --- | --- |
| `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md` | identity, the `@AGENTS.md` pointer, the stage map and loop |
| `status.yml` | work type, trigger, state, project, template |
| `_config/brief.md`, `_config/sources/` | per-deck inputs from the operator |
| `_config/brand.md`, `_config/brand/` | brand only: colors, type, logo, assets (from `setup/questionnaire.md`) |
| `_config/deck-types-and-structures.md` | 6 types, 8 structures, monthly-review composite, executive defaults |
| `_config/slide-roles-and-layouts.md` | 15 executive and 6 technical roles; layouts L01-L20 with block specs |
| `_config/diagram-standards.md` | 11 diagram standards |
| `_config/quality-guidelines.md` | slide (Q1-Q10) and deck (D1-D6) guidelines, specific-text rules |
| `_config/citation-rule.md` | the hard rule and edge cases E1-E5 |
| `_config/retro.md` | the retro's sections |
| `stages/01_brief-sources` to `07_retro` | one `CONTEXT.md`, `output/`, and `references/` where needed |
| `docs/` | this design and the iteration records; never copied into an instance |

## 4. Behavior
| Stage | Purpose | Output |
| --- | --- | --- |
| `01_brief-sources` | Structure the brief, register sources, extract facts | `brief.md`, `source-register.md` |
| `02_ghost-deck` | The argument as full-sentence headlines | `ghost-deck.md` |
| `03_mockup-gaps` | Layout per slide, five fields per block, gap requests | `mockup.md`, `mockup.html`, `gaps.md` |
| `04_fill` | Content from registered facts only, with superscripts and footers | `deck-content.md`, `fill-log.md` |
| `05_writing-check` | Remove AI tells and vague wording; facts untouched | `deck-content.md`, `writing-check-log.md` |
| `06_build` | Branded deck file and quality check | deck `.pptx`, `build-check.md` |
| `07_retro` | What the run taught | `retro.md` |

**Evidence loop.** After `03`, the operator either gathers what `gaps.md` asks for (into
`_config/sources/`) and reruns `01`, `02`, `03`, or accepts each remaining gap as a visible placeholder and
moves to `04`. A rerun replaces that stage's output; `01` keeps source IDs stable across rounds.

**Fact flow.** `01` extracts facts with verbatim excerpts; `04` may cite only those rows; `05` must leave
numbers, superscripts, footers and placeholders identical; `06` must not fill anything. That chain is how
the citation rule is enforced without trusting any one stage.

**Writing check.** `05_writing-check/references/writing-check.md` adapts the workshop's humanize-writing
pass for slides. It drops that pass's "add concrete detail" step, which would conflict with the citation
rule, and exempts slide structure (three reasons, parallel table rows) from its list rules.

## 5. Acceptance Criteria
| ID | Criterion | Check |
| --- | --- | --- |
| AC-1 | The template is well formed, including a final retro stage | `Test-Workspace.ps1 -Template` on this folder: no FAIL or WARN |
| AC-2 | Every relative path in the contracts resolves | `python -I _tools/links.py` on this folder: no broken links |
| AC-3 | A dry run with a made-up brief and two made-up sources runs 01 to 07, gated, with one loop round | `manual: run each stage; confirm nothing outside that stage's output/ changed and the gap list drove the loop` |
| AC-4 | No invented figure survives to the deck | `manual: in the dry run, leave one figure unsourced; confirm it stays a placeholder through 06 and appears in gaps.md and fill-log.md` |
| AC-5 | No project, client or person name is in the template | `Test-Scrub.ps1 -Path <this folder>`: 0 term matches |

## 6. Known Limits
- `06_build` names the file but not the tool that builds it; trial runs decide.
- Citation edge cases E1-E5 are proposals the operator has not confirmed.
- Read-mode density values and the seven-element diagram cap are unsourced starting defaults.
- Training layouts (key terms, worked example, practice, recap) are not drawn.
- Every stage reads several `_config` files; `slide-roles-and-layouts.md` is the largest. Watch the
  per-stage context size in trial runs.

## 7. History
- `docs/iterations/001-draft`: first draft from the operator's research doc, for trial on the work computer.
