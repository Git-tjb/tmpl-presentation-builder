# Stage 06: Build

**Purpose:** Produce the deck file: the approved content, in the role layouts, with the brand applied.
Brand supplies colors, type, logo and assets; it never changes the layout, the headline or the content.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../05_writing-check/output/deck-content.md` | the content, final |
| 4 | `../03_mockup-gaps/output/mockup.md` | layout ID and block placement per slide |
| 4 | `../01_brief-sources/output/brief.md` | deck mode |
| 3 | `../../_config/brand.md` and `../../_config/brand/` | colors, fonts, logo, assets, footer items |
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

## Outputs
| File | Destination |
| --- | --- |
| `{{deck-name}}.pptx` | `output/` |
| `build-check.md` | `output/` |

## Verify
- [ ] Slide count, order and headlines match `deck-content.md` exactly
- [ ] Every footer title is a working hyperlink; every superscript survives in the file
- [ ] No text below the size default for the deck mode, or the exception is noted
- [ ] Placeholders are visible; nothing was filled during the build

## Human Check
Open the deck. Read the headlines in slide sorter view, then click three footer links. Edit in place, or
send the slide back to the stage where its problem started.
