# Citation Rule

This rule holds at every stage. A stage that cannot meet it leaves a placeholder and lists the gap; it never
fills the hole with a plausible value.

## The rule
1. **Nothing is invented.** Every number, date, name, quote, percentage, cost, count and factual claim on a
   slide comes from a source registered in `../stages/01_brief-sources/output/source-register.md`. Rounding
   and unit conversion are allowed and are noted in the speaker notes.
2. **Superscript where shown.** Each sourced figure or claim carries a superscript number at the point it
   appears on the slide (in a chart, on the label or data note; in a diagram, on the callout).
3. **Footer per slide.** The bottom of the slide lists that slide's sources in superscript order:
   `1 Document Title` with the title hyperlinked to the source URL. Numbering restarts on every slide.
4. **Unsourced stays visible.** A value without a source is written as a bracketed placeholder, for
   example `[figure needed: Q3 incident count, from the ops report]`, and appears on the gap list. It is never removed silently.
5. **Briefs are not sources of fact.** The brief sets audience, purpose and asks. A figure that appears only
   in the brief is a gap until a source document confirms it, unless the operator registers the brief's
   author as the source (see edge case E4).

## Footer details
- Add a date or page to the footer line when the document has several versions or is long.
- One source can cover several items on a slide: reuse its number rather than repeating the footer line.
- The placeholder form is `[figure needed: what, from where]`.

## Edge cases (proposed in the brief, not yet confirmed by the operator)
| ID | Case | Proposed handling |
| --- | --- | --- |
| E1 | Derived number (a total or percentage computed from sourced inputs) | Cite the inputs; show the calculation in the speaker notes, so the number is never presented as if a source stated it |
| E2 | Internal document with no public URL | Use the internal link (SharePoint, Drive, wiki). For an external audience who cannot open it, keep title and date and drop the link |
| E3 | PDF or printed deck | Links stop working, so the title and date must stand on their own |
| E4 | The team's own judgment or analysis | Label it ("Team estimate", "Assessment") rather than leaving it unmarked or citing a document that does not state it |
| E5 | Diagrams | A current-state diagram cites the document or system inventory it was drawn from; a target-state diagram is labeled as the proposal |

## What a check looks for
- Every digit on a slide has a superscript, or sits inside a bracketed placeholder.
- Every superscript resolves to a footer line on the same slide, and every footer line to a register entry.
- No register entry is cited for something its own excerpt does not say.
