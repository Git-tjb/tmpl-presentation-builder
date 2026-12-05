# Drawing the Mockup

The mockup shows structure, not style. It is deliberately unbranded so attention stays on the argument.

- One self-contained HTML file: inline styles, no scripts, fonts or images from outside the file.
- Start each frame from its layout's archetype in `../../../_config/layouts/` (960 x 540 px): copy the
  frame's markup and replace the placeholder headline and block text with this slide's. Keep the
  archetype's positions and proportions; add or drop an optional block as the slide needs.
- One frame per slide, stacked vertically with the slide number, role and layout ID above each frame.
- Headline at the top of each frame as text in brackets, at the size ratio of the real slide.
- Each block is a dashed grey box, sized and placed as in the layout. Inside it show: the label, the
  point, the form, and the evidence status and source.
- Show status by word and by border: have = solid border, partial = dashed, missing = dotted with the
  word MISSING. Never by color alone.
- Sketch the form inside the box where it helps (bars for a bar chart, boxes and arrows for a diagram)
  using plain shapes; no real data values.
- Leave the source footer zone empty but visible on each frame.
- Appendix slides follow the main deck, labeled A1, A2, ...
