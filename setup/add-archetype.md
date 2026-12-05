# Add a Slide Archetype From an Example Slide

Run when the operator provides a slide they like and asks to add it to the archetype library. This
procedure is not a stage: it changes the template's library, not a deck. Run it in the template repo (or
the operator's own copy of it) so every later deck gets the archetype. Run in an instance, the archetype
serves that deck only, until it is carried to the template.

## Inputs
| Path | Use |
| --- | --- |
| `../_config/layouts/intake/` | the example slide: a screenshot, a PDF page or a `.pptx`; optionally a note on what the operator liked |
| `../_config/layouts/catalog.md` | the intent vocabulary, existing archetypes and their tags |
| `../_config/slide-roles-and-layouts.md` | roles, and the block specs of existing layouts |
| `../_config/layouts/` | existing archetype files, for the near-match check and the drawing style |

## Rules
- **Structure only.** The archetype keeps the arrangement of blocks and the messaging pattern. It never
  keeps the example's text, numbers, names, logos, images, colors or fonts. Placeholder wording replaces
  all of it, in the same style as the existing archetypes.
- **The example never leaves the intake folder.** `_config/layouts/intake/` is gitignored; nothing in it is
  committed, quoted or copied elsewhere.
- **Near-match first.** Prefer a variant (a letter suffix, L03b) or a tag change to an existing archetype
  over a new one, when the example differs only in proportions or one optional block.

## Process
1. **Read the example.** For a `.pptx`, read the slide's shapes and positions; for an image or PDF, read it
   visually. If the operator's note says what they liked, keep that in view.
2. **Break it down.** Write `intake/breakdown.md`:
   - **Headline pattern:** claim, question or label; length; what it states.
   - **Blocks:** for each, top to bottom and left to right: label, point (what it communicates, in general
     terms), form (chart type, table, diagram, text) and approximate share of the slide.
   - **Reading order:** where the eye lands first, and the path after that.
   - **Emphasis:** what is highlighted, and how (size, color, position, callout).
   - **Density:** number of groups, and whether it suits a presented or a read deck.
   - **Messaging pattern:** the argument the slide makes, in one line (for example "claim, then one
     comparison that proves it, then the consequence").
3. **Map it.** Choose the slide role it serves (from `slide-roles-and-layouts.md`) and its intents (from the
   catalog's vocabulary). If no intent fits, propose a new one with a one-line definition.
4. **Check for a near-match.** Compare it with the archetypes whose role or intent match. Decide:
   - **variant** of an existing archetype (next letter after its ID: L03b, L03c),
   - **new** archetype (next free number: L21, ...),
   - **retag** an existing archetype instead, when it already has this structure,
   - **not worth adding**, when it duplicates an archetype as it is.
   Record the decision and the reason in `breakdown.md`.
5. **Draft.** Unless the decision is retag or not worth adding, write in `intake/`:
   - `<id>-draft.html`: the archetype, drawn like the existing ones: a self-contained 960 x 540 grey-box
     frame, dashed blocks with label, point, form, and evidence and source lines; placeholder headline in
     brackets; inline styles only, no scripts, images, fonts or links from outside the file. Its header
     comment names the layout, says "Grey-box structure only, unbranded", and gives the messaging pattern.
   - `<id>-draft.md`: the proposed catalog row (ID, file, name, roles, intents, evidence form, deck types,
     use when) and the proposed block-spec row for `slide-roles-and-layouts.md`.
   For a retag, write only the proposed catalog change in `<id>-draft.md`.
6. **Stop.** The operator opens the draft archetype and reads the breakdown and the proposed rows. They
   approve, edit or reject them.
7. **On approval, add it to the library:**
   1. Save the archetype as `_config/layouts/<id>-<short-name>.html` (lowercase, kebab-case).
   2. Add the catalog row to `_config/layouts/catalog.md`, and any new intent to its vocabulary.
   3. Add the block-spec row to `_config/slide-roles-and-layouts.md`.
   4. Add the archetype to `_config/layouts/index.html`, in the group of its role.
   5. Commit on a branch and open a pull request on the template. Delete the intake files once it merges.

## Verify
- [ ] The draft contains none of the example's text, numbers, names, logos, images, colors or fonts
- [ ] The draft is self-contained: no scripts and no outside links, images or fonts
- [ ] Its intents are all in the catalog's vocabulary, or a new intent is proposed with a definition
- [ ] The near-match decision names the closest existing archetypes and why this differs
- [ ] Nothing from `intake/` is staged for commit
