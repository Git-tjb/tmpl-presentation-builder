---
component: tmpl-presentation-builder
kind: template
version: 0.0.0
---
# Presentation Builder Template Design

## 1. Purpose and Scope
A workflow template for building one executive information deck argument-first: brief and sources, ghost
deck, mockup with gap list (looped until the evidence is in), written from sources only and revised for the audience and the operator's style, and
the branded build. It is a `pipeline` with a human gate at every stage boundary (`trigger: manual`).

In scope: decision, status, technical review and briefing decks, mixed decks such as monthly reviews, and
technical explanation slides (current versus target, deployment scenarios, functional architecture,
function explainers, implementation differences, appendix detail). Out of scope for now: keynote, brand
and launch decks; persuasion and training decks are supported by the structures but not tuned.

The content basis is the operator's doc "Presentation types and narrative structures"
(https://claude.ai/artifact/WXp82AvkN1YvwSwbkgJweP) and the layout canvas "Executive slide layout
wireframes" (https://claude.ai/artifact/1QzXyMASeDAkf11BDLyQgq). The canvas's 20 wireframes are carried in
`_config/layouts/` as self-contained archetypes, so the template no longer depends on the canvas.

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
| `_config/brand/` | an optional brand package: `brand.md` (profile), `brand-sources.md`, `assets/`; blank by default |
| `_config/deck-types-and-structures.md` | 6 types, 8 structures, monthly-review composite, executive defaults |
| `_config/slide-roles-and-layouts.md` | 15 executive and 6 technical roles; layouts L01-L20 with block specs |
| `_config/layouts/` | one grey-box archetype per layout (`l01-...html` to `l20-...html`), `index.html` showing all, and `catalog.md`: each archetype's tags and the intent vocabulary |
| `_config/diagram-standards.md` | 11 diagram standards |
| `_config/quality-guidelines.md` | slide (Q1-Q10) and deck (D1-D6) guidelines, specific-text rules |
| `_config/citation-rule.md` | the hard rule and edge cases E1-E5 |
| `_config/writing-style.md` | the operator's writing style, or a pointer to a style guide |
| `_config/retro.md` | the retro's sections |
| `stages/01_brief-sources` to `06_retro` | one `CONTEXT.md`, `output/`, and `references/` where needed |
| `docs/` | this design and the iteration records; never copied into an instance |

## 4. Behavior
| Stage | Purpose | Output |
| --- | --- | --- |
| `01_brief-sources` | Structure the brief, register sources, extract facts, settle the brand | `brief.md`, `source-register.md`, `brand/` |
| `02_ghost-deck` | The argument as full-sentence headlines; each slide's intent and archetype options | `ghost-deck.md` |
| `03_mockup-gaps` | Layout per slide, five fields per block, gap requests; frames start from the archetypes | `mockup.md`, `mockup.html`, `gaps.md` |
| `04_write` | Content from registered facts only, with superscripts and footers, revised in a quality loop until clear for the audience and in the operator's style; facts untouched by revision | `deck-content.md`, `write-log.md` |
| `05_build` | Branded deck file, quality check, reusable brand package | deck `.pptx`, `build-check.md`, `brand-package/` |
| `06_retro` | What the run taught, and layouts worth adding to the library | `retro.md`, `layout-candidates/` |

**Evidence loop.** After `03`, the operator either gathers what `gaps.md` asks for (into
`_config/sources/`) and reruns `01`, `02`, `03`, or accepts each remaining gap as a visible placeholder and
moves to `04`. A rerun replaces that stage's output; `01` keeps source IDs stable across rounds.

**Brand flow.** `01` settles each brand aspect (identity, color, type, iconography, imagery, tone of voice,
visual template) in a fixed order: an existing package in `_config/brand/`, a package the operator says is
stored elsewhere, the operator's links and files, a quick search of official sources, then the
questionnaire for what is still open. Every value names its source; none is guessed. `04` reads only the
tone of voice. `05` builds from `01`'s profile and saves it, with its assets and the build's styling
decisions, as `brand-package/`. Copied into the next instance's `_config/brand/`, that package skips the
search and the questions. Brand is resolved inside `01` rather than in setup so every stage still writes
only to its own `output/`.

**Archetype library.** Each layout has a rule (its row in `slide-roles-and-layouts.md`) and a drawing
(its archetype in `_config/layouts/`). `catalog.md` tags each archetype with the roles it serves, the
intents it fits (from a fixed vocabulary), its evidence form, the deck types it suits and when to use it;
it is the only place the role-to-layout mapping lives. `02` tags each slide's intent and lists the
archetypes whose role and intent match, so the storyline already knows which slides have a ready layout.
`03` picks from those options, copies the archetype frame and fills it in, which keeps mockups
consistent from run to run; a slide no layout fits is drawn from scratch and marked
`new layout`. `06` copies frames worth keeping into `layout-candidates/` with placeholder wording and proposed tags,
and proposes retags where options missed the archetype the operator chose; and the
operator adds them to the template by pull request: next free ID for a new layout, a letter suffix for a
variant. `setup/add-archetype.md` adds one from an example slide the operator drops in
`_config/layouts/intake/` (gitignored): it breaks the slide down (headline pattern, blocks, reading order,
emphasis, density, messaging pattern), maps it to a role and intents, checks for a near-match (variant,
new, retag or not worth adding), drafts the archetype and its rows in `intake/`, and stops for review
before anything joins the library. Archetypes are structure only; brand comes from the brand package.

**Fact flow.** `01` extracts facts with verbatim excerpts; `04` may cite only those rows, and its quality loop
must leave numbers, superscripts, footers and placeholders identical to its draft; `05` must not fill
anything. That chain is how
the citation rule is enforced without trusting any one stage.

**Quality loop.** `04_write` drafts, then reviews and revises every line until it passes a quality bar:
understood by this audience on first read, says why it matters to them, follows
`_config/writing-style.md`, specific, fits the deck mode, and free of the tells in its writing-check
reference. At most three rounds; a line that still fails is logged with the reason. Where the operator's
style and a default conflict, the style wins, except the citation rule. Writing and checking were
separate stages; they were combined so the check judges the writing against the audience and the
operator's style, and the operator reviews once.

**Writing check.** `04_write/references/writing-check.md` adapts the workshop's humanize-writing
pass for slides. It drops that pass's "add concrete detail" step, which would conflict with the citation
rule, and exempts slide structure (three reasons, parallel table rows) from its list rules.

## 5. Acceptance Criteria
| ID | Criterion | Check |
| --- | --- | --- |
| AC-1 | The template is well formed, including a final retro stage | `Test-Workspace.ps1 -Template` on this folder: no FAIL or WARN |
| AC-2 | Every relative path in the contracts resolves | `python -I _tools/links.py` on this folder: no broken links |
| AC-3 | A dry run with a made-up brief and two made-up sources runs 01 to 06, gated, with one loop round | `manual: run each stage; confirm nothing outside that stage's output/ changed and the gap list drove the loop` |
| AC-4 | No invented figure survives to the deck | `manual: in the dry run, leave one figure unsourced; confirm it stays a placeholder through 05 and appears in gaps.md and write-log.md` |
| AC-5 | No project, client or person name is in the template | `Test-Scrub.ps1 -Path <this folder>`: 0 term matches |

## 6. Known Limits
- `05_build` names the file but not the tool that builds it; trial runs decide.
- Citation edge cases E1-E5 are proposals the operator has not confirmed.
- Read-mode density values and the seven-element diagram cap are unsourced starting defaults.
- The brand search needs an agent with web access, and cannot reach internal brand sites; those become
  questions for the operator.
- Training layouts (key terms, worked example, practice, recap) are not drawn.
- Every stage reads several `_config` files; `slide-roles-and-layouts.md` is the largest. Watch the
  per-stage context size in trial runs.

## 7. History
- `docs/iterations/001-draft`: first draft from the operator's research doc, for trial on the work computer.
