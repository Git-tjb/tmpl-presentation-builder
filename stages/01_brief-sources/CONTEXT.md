# Stage 01: Brief and Sources

**Purpose:** Fix what the deck is for before anything is read for content, then read every source against
that purpose. The brief is processed first so the sources inform the message rather than set it. This
stage also builds the only list of facts the later stages may use, and settles the brand the deck will
wear.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 3 | `../../_config/brief.md` | the operator's brief, in any shape |
| 3 | `../../_config/sources/` | source documents, and `links.md` if the operator listed URLs there |
| 3 | `../../_config/deck-types-and-structures.md` | type and structure choice |
| 3 | `../../_config/citation-rule.md` | what counts as a usable fact |
| 3 | `references/brief-template.md` | the shape of `brief.md` |
| 3 | `references/source-register-template.md` | the shape of `source-register.md` |
| 3 | `../../_config/brand/` | an existing brand package, or brand files and `links.md` from the operator |
| 3 | `references/brand-resolution.md` | how to settle the brand, in which order |
| 3 | `../../setup/questionnaire.md` | questions for brand aspects nothing else settled |
| 4 | `output/` | on a rerun, the previous register and brand: keep source IDs stable, keep `brand/` |

## Process
1. Read `_config/brief.md` alone. Write `brief.md` from the template: audience, the job they have
   afterwards, deck type (or main type plus borrowed parts), structure, deck mode, setting and date, the
   ask, the operator's current answer, constraints, and the brand (whose brand, and any links to brand
   materials). Mark each field the brief did not state as
   `[not stated]`; never fill it by guessing.
2. Write the key question the deck must answer, as one sentence, and the operator's working answer.
3. Read each source in `_config/sources/` against the key question. Register it with a stable ID (S1, S2,
   ...): exact document title, URL or location, date or version, owner, and how it bears on the question.
   On a rerun, keep existing IDs and add new ones after them.
4. Extract the facts the deck could use into the register's fact table, one row per fact: fact ID (S2-F3),
   the value or claim as the source states it, page or section, and a short verbatim excerpt. Extract
   only what the source says; derived values are not facts here.
5. List conflicts between sources, and between sources and the brief, in the register. Do not resolve them.
6. List what the brief needs that no source covers yet, as early gaps.
7. Settle the brand per `references/brand-resolution.md`: use an existing package if there is one, else
   ask whether one is stored elsewhere, else use the operator's brand links and files, then a quick search
   of official sources, then the questionnaire for whatever is still open. Write the profile, the source of
   every aspect, and copies of the files the deck needs. On a rerun, keep `output/brand/` unless the
   operator asks to redo it.

## Outputs
| File | Destination |
| --- | --- |
| `brief.md` | `output/` |
| `source-register.md` | `output/` |
| `brand/brand.md` | `output/` (the brand profile, in the shape of `_config/brand/brand.md`) |
| `brand/brand-sources.md` | `output/` (which source settled each aspect, and open questions) |
| `brand/assets/` | `output/` (logo, template, icon and other brand files the deck uses) |

## Verify
- [ ] Every brief field is filled from the operator's words or marked `[not stated]`
- [ ] The deck type follows from what the audience must do afterwards, not from the topic
- [ ] Every file in `_config/sources/` is registered, or listed as unreadable with the reason
- [ ] Every fact row has a source ID, a location and a verbatim excerpt
- [ ] No fact row contains a value the excerpt does not show
- [ ] Every brand aspect is settled with a named source, or marked `[not found]` with a question for the
      operator; no brand value is guessed
- [ ] Every file the brand profile names is in `output/brand/assets/`

## Human Check
Read `output/brief.md`: is the key question the one the audience actually has, and is the ask right?
Skim the fact table for misreads. Read `output/brand/brand-sources.md`: are these the right sources for
each aspect, and is anything official missing? Answer its open questions. Edit in place; later stages read
whatever is left here.

## Common Failure Modes
- Letting the richest source choose the storyline. The brief sets the question; sources answer it.
- Paraphrasing a figure in the fact table so it drifts from the source (rounding, unit changes).
- Registering a source by file name instead of its document title; the slide footer needs the title.
- Taking brand colors or fonts from an unofficial site, or from memory, instead of an official source.
- Searching for the brand when a package already exists.
