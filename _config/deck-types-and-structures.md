# Deck Types and Structures

Choose the type by **what the audience must do when the last slide ends**, then start from that type's
structure. The first four types are executive information presentations (the current focus). Keynote,
brand and launch decks are out of scope.

## Types
| Type | Audience's job afterwards | Typical examples | Default structure | What the first content slide says |
| --- | --- | --- | --- | --- |
| Decision | Choose or approve | Investment ask, vendor selection, go/no-go | Pyramid (SCQA) or Options analysis | The recommendation and the ask, with deadline |
| Status | Know whether to intervene | Program status, steering committee | State, exceptions, asks | Overall state in one sentence, then what needs them |
| Technical review | Judge whether a design is sound | Solution architecture review, design review | Problem to recommended design | The recommended design and its main trade-off |
| Briefing | Understand a situation well enough to act | Threat or market assessment, incident readout | Key judgments first | The key judgments with confidence levels |
| Persuasion | Change a belief or commit to a change | Transformation case, new-initiative pitch | What is versus what could be | The gap between today and the better future |
| Training | Be able to do something | Onboarding, process enablement | Teaching sequence | What they will be able to do by the end |

Mixed decks are normal. Treat the type as the deck's main job and borrow structures for sections that do a
different job.

## Structures (default sequences of slide roles)
Roles are defined in `slide-roles-and-layouts.md`. A short deck merges roles; a long one repeats Evidence
once per supporting point.

| Structure | Slide sequence | Use for | Basis |
| --- | --- | --- | --- |
| Pyramid (SCQA) | Title and ask, Executive summary, Context, Complication, Evidence (one per supporting point), Risks, Decision and next steps | Decisions with one clear recommendation | Minto; consulting practice |
| Options analysis | Title and ask, Executive summary, Complication with decision criteria, Options comparison, Evidence per option, Recommendation, Risks, Roadmap, Decision and next steps | Decisions where the audience expects alternatives | Abela; ICD 203 analysis of alternatives |
| State, exceptions, asks | Executive summary (overall state), Status scorecard, Evidence (one per exception), Roadmap, Decision and next steps (asks) | Recurring status, steering committees | BLUF; Writing for Busy Readers |
| Problem to recommended design | Executive summary, Complication (problem and requirements), Diagram or Current versus target, Options comparison or Deployment scenarios, Diagram (target design), Risks, Roadmap, Decision and next steps | Architecture and design reviews | Alley; Tufte; architecture decision record (context, decision, consequences) |
| Key judgments first | Key judgment (one per judgment), Evidence, Context, Options comparison (alternative explanations), Decision and next steps (implications) | Briefings, assessments, incident readouts | ICD 203 |
| What is versus what could be | Context, Complication and Evidence alternating with Recommendation, Roadmap, Decision and next steps | Persuasion with a resistant audience | Duarte (untested) |
| Motivated sequence | Attention, Complication, Recommendation, Evidence of the future state, Decision and next steps | Short persuasive talks | Monroe (one controlled test found no attitude benefit) |
| Teaching sequence | Title (objective), key terms, Diagram (one concept per segment), Worked example, Practice, Recap | Training | Mayer pre-training and segmenting |

**Ghost deck test (first five structures):** the slide headlines alone, read in order, tell the whole
argument.

## Composite: monthly review
1. Executive summary: overall state in one sentence, then the decisions needed this month, by name.
2. For information: Status scorecard, then one Evidence slide per exception.
3. For decision: one block per item: Complication, then Options comparison or Recommendation, then Risks
   where they matter.
4. Roadmap: next period's milestones and gates.
5. Decision and next steps: every ask in one place, with owner and date.

Name the decisions in the summary so they survive a meeting that runs out of time. Open each part with a
headline that states its job ("For decision: approve the Q1 vendor change").

## Executive defaults
- The lead slide carries the bottom line: the answer, the ask, or the overall state.
- Few asks, each naming who decides what by when. The ask appears in the summary and on the closing slide
  in the same words.
- Order by decision or task, not by topic or team.
- Uncertainty in words with its basis (ICD 203 likelihood terms).
- Alternatives shown for any recommendation, including "do nothing" when it is real.
- Detail goes to a labeled appendix slide, referenced from the main deck by label ("See A3").
