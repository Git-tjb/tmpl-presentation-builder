# Setup: brand questions

Not needed when a brand package exists: a filled-in `../_config/brand/brand.md` (for example one copied
from an earlier deck's `stages/05_build/output/brand-package/`) is used as it is.

Otherwise `01_brief-sources` settles the brand from the operator's links, files and a quick search of
official sources, and asks only the questions below for aspects still open. Its answers go into
`stages/01_brief-sources/output/brand/brand.md`. To fill in a brand once for every deck (for example in a
private copy of this template), answer them all into `../_config/brand/brand.md` instead, with brand files
in `../_config/brand/assets/`.

The corporate template supplies **brand only**: colors, type, design style, logo and assets. Slide structure
comes from the role layouts in `../_config/slide-roles-and-layouts.md`, never from the template's own
layouts.

1. Which organization's brand applies, and which corporate template or brand guide? Give the file (for
   example a `.potx` or `.pptx`) or a link.
2. Brand colors: primary, secondary, accent, text, background, as hex values. Which color is used for
   emphasis, and which color marks "changed" in diagrams?
3. Fonts: headline font and body font. If the brand font is not installed where the deck is opened, what is
   the fallback?
4. Logo: which file, and where it may appear (title slide only, every slide footer).
5. Iconography and imagery: icon set and style, photo or illustration style, diagram shape library.
6. Tone of voice: how the brand writes, and any terms to use or avoid.
7. Slide size: 16:9 unless the brand says otherwise.
8. Default deck mode: presented (projected while speaking) or read (sent as a pre-read). The brief can
   override this per deck.
9. Footer convention: anything the brand requires in every footer (classification label, page numbers).
