# Archetype Catalog

One row per slide archetype in this folder, tagged so a slide's intent can find the archetypes that fit
it. `02_ghost-deck` reads this file to list each slide's archetype options; `03_mockup-gaps` picks from
them. This file is the only place a layout's tags live, including which roles it serves. The block rules
for each layout are in `../slide-roles-and-layouts.md`. New archetypes come from retro layout candidates,
or from an example slide the operator provides, through `../../setup/add-archetype.md`.

## How matching works
For each slide, an archetype is an option when:
1. one of its **roles** is the slide's role, and
2. one of its **intents** is the slide's intent.

Rank the options by how well **evidence form** fits the planned evidence, then by **deck types** fitting the
brief's deck type, then by **use when**. List up to three, best first. No row matches both: list
archetypes that match the intent alone, marked `intent only`; none at all: `none`, and `03_mockup-gaps`
draws a new layout.

## Intent vocabulary
Tag with these words only. A new archetype that needs a new intent adds it here, with its definition, in
the same pull request.

| Intent | The slide is there to |
| --- | --- |
| ask | state what the audience is asked to do, and by when |
| summarize | give the answer and its reasons up front |
| prove-claim | back one claim with one piece of evidence |
| show-change | show how something moved over time, or the gap that opened |
| compare-states | set two states side by side on the same scale (before and after, current and target) |
| look-up-values | give values the audience will read or look up, not just see the shape of |
| choose-option | compare options against agreed criteria |
| recommend | say what to do, the result to expect and what it costs |
| assess-risk | show the biggest risks and how they are contained |
| plan-timeline | show when outcomes arrive and what gates them |
| report-status | show the state of work and which items need attention |
| explain-structure | show how the parts of something fit together |
| explain-flow | show how something moves through steps or components |
| compare-implementations | show where two ways of doing the same thing diverge, and what each difference costs |
| judge | state a judgment, its confidence and its basis |
| decide | get a decision and assign next steps |
| reference | hold detail the main argument points to |

## Catalog
Deck types are those in `../deck-types-and-structures.md`; `any` means no preference. Tags are starting
values; trial runs refine them through the retro's Layout Candidates.

| ID | File | Name | Roles | Intents | Evidence form | Deck types | Use when |
| --- | --- | --- | --- | --- | --- | --- | --- |
| L01 | `l01-title-and-ask.html` | Title and ask | Title and ask | ask | text | any | Opening slide; the title is the ask, not a topic |
| L02 | `l02-exec-summary.html` | Executive summary | Executive summary | summarize | text, one key number | any | The answer with two to four reasons, each with one proof number |
| L03 | `l03-claim-one-chart.html` | Claim and one chart | Context, Complication, Evidence | prove-claim, show-change | chart (line, bar, stacked bar) | any | One comparison proves the claim and its shape is the point |
| L04 | `l04-side-by-side.html` | Claim and side-by-side | Context, Complication, Evidence | compare-states, show-change | two charts, same type and scale | any | The claim is the difference between two states or groups |
| L05 | `l05-claim-table.html` | Claim and compact table | Context, Complication, Evidence | prove-claim, look-up-values | table, 3-7 rows | any | The audience needs the values themselves, not the shape |
| L06 | `l06-options.html` | Options comparison | Options comparison | choose-option | matrix, options by criteria | Decision, Technical review, Briefing | Two to four options scored on agreed criteria, including do nothing |
| L07 | `l07-recommendation.html` | Recommendation | Recommendation | recommend | text, one or two numbers | Decision, Persuasion | What to do, the expected result and the cost, on one slide |
| L08 | `l08-risks.html` | Risks | Risks | assess-risk | table, risk register | Decision, Technical review | Three to five risks by exposure, with mitigations and owners |
| L09 | `l09-roadmap.html` | Roadmap | Roadmap | plan-timeline | timeline, lanes and gates | Decision, Status, Technical review, Persuasion | Workstreams over time with decision gates and dependencies |
| L10 | `l10-status.html` | Status scorecard | Status scorecard | report-status | scorecard | Status | Recurring status: state per workstream, exceptions and asks |
| L11 | `l11-diagram.html` | Diagram with callouts | Diagram | explain-structure, explain-flow | diagram with callouts | Technical review, Briefing, Training | One structure or flow with the one thing to notice called out |
| L12 | `l12-key-judgment.html` | Key judgment | Key judgment | judge | text, sourced basis | Briefing | A judgment with a likelihood term, its basis and what would change it |
| L13 | `l13-decision-next-steps.html` | Decision and next steps | Decision and next steps | decide, ask | text, action list | any | Closing slide: the decision in one sentence, then owners and dates |
| L14 | `l14-appendix.html` | Appendix reference | Appendix reference | reference, look-up-values | labeled chunks, dense tables | any | Detail a main-deck slide points to, one information type per block |
| L15 | `l15-current-target.html` | Current versus target | Current versus target | compare-states, explain-structure | two diagrams, same positions | Technical review, Persuasion | What changes between today's and the target architecture or process |
| L16 | `l16-deployment-scenarios.html` | Deployment scenarios | Deployment scenarios | choose-option, explain-structure | two or three small diagrams, comparison strip | Technical review, Decision | Which deployment fits which condition |
| L17 | `l17-functional-architecture.html` | Functional architecture | Functional architecture | explain-structure | layered capability map | Technical review, Training | How functions fit together and which part is in scope |
| L18 | `l18-function-explainer.html` | Function explainer | Function explainer | explain-flow | inputs-function-outputs flow, key facts | Technical review, Training | What one function does and why it matters to this audience |
| L19 | `l19-implementation-differences.html` | Implementation differences | Implementation differences | compare-implementations, explain-flow | aligned swimlanes, impact table | Technical review, Decision | Where two implementations diverge and what each difference costs |
| L20 | `l20-appendix-detail.html` | Appendix detail | Appendix detail | reference, explain-structure | locator, detailed diagram, element table | Technical review | A zoomed-in diagram the main deck points to |

Roles with no archetype yet: Worked example (and the training roles: key terms, practice, recap).
