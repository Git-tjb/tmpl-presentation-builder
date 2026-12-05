# Diagram Standards

Applies to every diagram role (Diagram, Current versus target, Deployment scenarios, Functional
architecture, Function explainer, Implementation differences, Appendix detail).

1. **One message per diagram.** The headline states it; everything not needed for it is greyed or removed.
2. **Zoom level fits the audience.** Executives see context and capabilities; reviewers see applications
   and data stores; the appendix holds component and deployment detail (C4 levels: context, container,
   component, code).
3. **Zoom out by judgment, not by shrinking.** Cluster tightly coupled parts, drop attributes, omit what
   the question does not need (Hohpe).
4. **Every element has a name, a type and a one-line responsibility.** Add technology only where the
   audience needs it (C4 notation).
5. **Every line has one direction and a specific label.** "Sends order events to", not "uses"; add the
   protocol between applications.
6. **Every diagram has a legend;** acronyms are expanded on the slide or in the legend.
7. **Positions stay fixed across comparisons.** Current and target, or scenario A and B, share one layout
   so only the differences move (Tufte small multiples).
8. **One change key everywhere:** new, changed, retired, unchanged, shown by shape or line style as well as
   color so it survives greyscale printing and color blindness.
9. **Numbered callouts carry the explanation.** Markers on the diagram link to short text beside it, not
   text boxes scattered across the drawing.
10. **Icons only where they speed recognition.** Labeled boxes do the work; vendor icon grids add load.
11. **Overview in the deck, detail in the appendix.** Each appendix detail shows a locator thumbnail and a
    label the main deck points to ("See A3: integration layer").

Element cap: at most about seven elements on a main-deck diagram; more goes to an appendix detail. This
cap is a starting default with no published source.

Sourcing: a current-state diagram cites the document or system inventory it was drawn from; a target-state
diagram is labeled "Proposed" (see `citation-rule.md`).

Evidence strength: practitioner standards. C4's rules match Mayer's signaling and spatial-contiguity
findings, but no study tests C4 itself against audience understanding.
