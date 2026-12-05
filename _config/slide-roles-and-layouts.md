# Slide Roles and Layouts

A **role** is the job one slide does in the argument; it fixes what the headline must claim and what kind
of evidence goes in the body. A **layout** (L01 to L20) is the grey-box arrangement of blocks that
implements a role. Each layout is drawn as a grey-box archetype in `layouts/` (for example
`layouts/l03-claim-one-chart.html`; `layouts/index.html` shows them all). This file is the rule; the
archetype is the drawing of it. A new layout gets a row here and an archetype file there, with the next
free ID (L21, ...), or a letter suffix for a variant of an existing one (L03b).

Every block in a mockup carries five fields: **role label**, **point** (what it must communicate),
**form** (chart type, table, diagram or text), **evidence status** (have, partial, missing) and **source**
(register ID, or the likely source when missing).

## Executive roles
| Role | The headline must say | Default evidence form | Layouts |
| --- | --- | --- | --- |
| Title and ask | What you want from this audience, by when | Text only | L01 |
| Executive summary | The answer, plus two to four reasons | Grouped text; optional single key number | L02 |
| Context | The situation the audience already agrees with | One fact, chart or image they recognize | L03, L04, L05 |
| Complication | What changed or what is at stake, with a number | One chart showing the change or gap | L03, L04, L05 |
| Evidence | One supporting claim as a full sentence | One chart, side-by-side, or compact table, chosen by the comparison | L03, L04, L05 |
| Options comparison | Which option wins and on which criterion | Options-by-criteria matrix, winner marked | L06 |
| Recommendation | What to do and the main reason | Short rationale plus expected result | L07 |
| Risks | The biggest risk and how it is contained | Risk list: likelihood, impact, mitigation | L08 |
| Roadmap | When the outcome arrives and what gates it | Timeline with milestones and decision gates | L09 |
| Status scorecard | Overall state, and which items need attention | Workstreams by state, exceptions marked | L10 |
| Diagram | What the structure or flow is, and the one thing to notice | Architecture or process diagram with callouts | L11 |
| Key judgment | The judgment and its confidence level | Judgment, likelihood term, basis, what would change it | L12 |
| Decision and next steps | The decision needed, by whom, by when | Ask list with owners and dates | L13 |
| Worked example | The concept applied to one real case | Annotated example | (not drawn) |
| Appendix reference | A label for what this block lets them look up | Labeled chunks of one information type | L14 |

## Technical explanation roles
| Role | The headline must say | Default form | Layout |
| --- | --- | --- | --- |
| Current versus target | What changes between today and the target, and why it matters | Two diagrams, identical positions; elements marked new, changed, retired | L15 |
| Deployment scenarios | Which deployment fits which condition | Two or three small diagrams in one notation, comparison strip underneath | L16 |
| Functional architecture | How the functions fit together, and which part is in scope | Layered capability map, one-line responsibility per function | L17 |
| Function explainer | What one function does and why it matters to this audience | Inputs, function, outputs, plus key facts with sources | L18 |
| Implementation differences | Where two implementations diverge, and what each difference costs or buys | Aligned flows, numbered differences, impact table | L19 |
| Appendix detail | A label for the zoomed-in area | Locator thumbnail, detailed diagram, element table | L20 |

## Layout block specs
Blocks are listed top to bottom, left to right. "Headline" is always a full-sentence claim, at most two lines.

| ID | Layout | Blocks (label: point / default form) |
| --- | --- | --- |
| L01 | Title and ask | Headline: the ask ("Decision requested: approve X so that Y by Z") / Who and when: audience, meeting, date, decision deadline, one line / Why now (optional): one number with unit and source |
| L02 | Executive summary | Headline: the answer / Reason A, B, C: each a sentence plus one proof number / The ask: one line, set apart |
| L03 | Claim and one chart | Headline / Evidence: the one comparison that proves it; chart picked by comparison (time = line, ranking = bar, part of whole = stacked bar) / Callout: what to notice, 1-2 lines on the chart / So what (optional): one sentence |
| L04 | Claim and side-by-side | Headline / Left (before, current) and Right (after, proposed): same chart type and scale / Difference: the gap as one number |
| L05 | Claim and compact table | Headline / Evidence table: 3-7 rows, only what the claim needs, sorted by what matters, numbers right-aligned, units in headers, claim cells highlighted |
| L06 | Options comparison | Headline / Options by criteria: matrix, options as columns, criteria as rows, weights shown, includes do nothing, winner marked / Why not the others: one line per option |
| L07 | Recommendation | Headline / What we will do: 3-5 lines or a mini process / Expected result: 1-2 numbers with confidence / What it costs: money, people, time, what stops |
| L08 | Risks | Headline / Risk register: 3-5 rows by exposure, likelihood in defined terms, impact, mitigation, owner / What would change our view: one sentence with a threshold |
| L09 | Roadmap | Headline / Timeline: one lane per workstream, gates as markers, today line / Dependencies and asks: 2-4 lines |
| L10 | Status scorecard | Headline / Scorecard: workstream, state (word plus symbol), trend, next milestone, same order every period / Exceptions: what, why, fix / Asks: numbered, owner and date |
| L11 | Diagram with callouts | Headline / Diagram: only what the claim needs, focus area highlighted, rest greyed / Callout 1: the one thing to notice / Callout 2: the trade-off or constraint |
| L12 | Key judgment | Headline: judgment with likelihood term / Basis: three lines, each sourced / Assumptions: labeled list / Alternatives considered / What changed, what would change it |
| L13 | Decision and next steps | Headline / Decision: one yes-or-no sentence, dominant / Next steps: 3-5 items, action, owner, date |
| L14 | Appendix reference | Label headline / Blocks 1-4: one information type each (fact, concept, procedure, structure), same format for same type; dense tables allowed |
| L15 | Current versus target | Headline / Current state: diagram of only the touched parts / Target state: same positions, change key applied / Change key and summary: legend plus numbered list of the 2-3 changes that matter |
| L16 | Deployment scenarios | Headline / Scenario A, B, C: small diagrams, same notation and scale / Comparison strip: one row per deciding criterion (for example cost, latency, operations load, data residency) |
| L17 | Functional architecture | Headline / Capability map: layers (channels, functions, data, platform), in-scope part highlighted / Legend: layers, highlight, lines, acronyms |
| L18 | Function explainer | Headline / Inputs, function, outputs: left-to-right flow, labeled arrows / What it does: 2-3 lines / Key facts: 2-4 sourced numbers |
| L19 | Implementation differences | Headline / Aligned flows: two swimlanes, same step order, numbered divergence markers / Impact of each difference: table of difference, cost, time, risk |
| L20 | Appendix detail | Label headline / Locator: overview thumbnail with this area outlined / Detailed diagram: typed elements, labeled one-way lines, protocols / Element table: type, responsibility, technology |

## Choosing the chart (Zelazny)
The comparison the headline makes picks the form: change over time (line or column), ranking (horizontal
bar), part of a whole (stacked bar or 100% bar), correlation (scatter), distribution (histogram). Use a
table when people look up values; a chart when the shape is the point.
