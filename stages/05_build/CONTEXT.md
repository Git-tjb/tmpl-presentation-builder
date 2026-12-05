# Stage 05: Build

**Purpose:** Produce the deck file: the approved content, in the role layouts, with the brand applied.
Brand supplies colors, type, logo and assets; it never changes the layout, the headline or the content.
Then save the brand and how it was applied as a package the next deck can start from.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../04_write/output/deck-content.md` | the content, final |
| 4 | `../03_mockup-gaps/output/mockup.md` | layout ID and block placement per slide |
| 4 | `../01_brief-sources/output/brief.md` | deck mode |
| 4 | `../01_brief-sources/output/brand/` | brand profile (colors, fonts, logo, iconography, footer items), its sources, and assets |
| 3 | `../../_config/slide-roles-and-layouts.md` | layout block specs |
| 3 | `../../_config/diagram-standards.md` | diagrams |
| 3 | `../../_config/quality-guidelines.md` | the final check |
| 3 | `references/build-rules.md` | how each element is built |

## Process
1. Build one slide per entry in `deck-content.md`, placing blocks as the layout specifies. Use the brand
   template file only for its theme (colors, fonts, logo, assets), not its slide layouts.
2. Set text at the sizes for the deck mode; superscripts as real superscript; each footer line's document
   title as a live hyperlink to its URL.
3. Build charts from the data tables and diagrams from the element lists, per the build rules.
4. Keep placeholders visible in a style that cannot be mistaken for content.
5. Put the speaker notes in each slide's notes.
6. Check every slide against Q1 to Q10 and the deck against D1 to D6. Write `build-check.md`: one row per
   slide with pass, or the failed check and the reason it stands.
7. Save the brand package in `output/brand-package/`: copy `../01_brief-sources/output/brand/` (profile,
   sources, assets), add any brand file the build used that is not there yet, and fill in the profile's
   "Package from" field and Build decisions table: which file the theme came from, and how placeholders,
   charts, diagrams and tables were styled. The package holds brand only: no deck content, sources or
   project names.

## Outputs
| File | Destination |
| --- | --- |
| `{{deck-name}}.pptx` | `output/` |
| `build-check.md` | `output/` |
| `brand-package/` | `output/` (`brand.md`, `brand-sources.md`, `assets/`: copy its contents into a new instance's `_config/brand/` to reuse) |

## Verify
- [ ] Slide count, order and headlines match `deck-content.md` exactly
- [ ] Every footer title is a working hyperlink; every superscript survives in the file
- [ ] No text below the size default for the deck mode, or the exception is noted
- [ ] Placeholders are visible; nothing was filled during the build
- [ ] The brand package is self-contained: every file its `brand.md` names is in its `assets/`
- [ ] The brand package holds no deck content, source documents or project names

## Human Check
Open the deck. Read the headlines in slide sorter view, then click three footer links. Edit in place, or
send the slide back to the stage where its problem started. Skim `output/brand-package/brand.md`: is this
what the next deck for this brand should start from? Save the package wherever you keep reusable material.
