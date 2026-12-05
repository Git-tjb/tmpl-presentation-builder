# Setup: brand configuration

Run once per instance (or once in the template if every deck uses the same brand). Answers go into
`../_config/brand.md`; brand files go into `../_config/brand/`.

The corporate template supplies **brand only**: colors, type, design style, logo and assets. Slide structure
comes from the role layouts in `../_config/slide-roles-and-layouts.md`, never from the template's own
layouts.

1. Which corporate template or brand guide applies? Put the file (for example a `.potx` or `.pptx`) in
   `../_config/brand/` and give its file name.
2. Brand colors: primary, secondary, accent, text, background, as hex values. Which pair is used for
   emphasis, and which color marks "changed" in diagrams?
3. Fonts: headline font and body font. If the brand font is not installed where the deck is opened, what is
   the fallback?
4. Logo: file name in `../_config/brand/`, and where it may appear (title slide only, every slide footer).
5. Other assets: icon set, imagery, diagram shape library. File names in `../_config/brand/`.
6. Slide size: 16:9 unless the brand says otherwise.
7. Default deck mode: presented (projected while speaking) or read (sent as a pre-read). The brief can
   override this per deck.
8. Footer convention: anything the brand requires in every footer (classification label, page numbers).
