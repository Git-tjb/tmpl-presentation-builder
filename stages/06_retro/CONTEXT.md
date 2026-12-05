# Stage 06: Retro

**Purpose:** Record what this deck taught, while it is fresh. The retro is what the next version of this
template is built from, especially while the template is in trial.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../01_brief-sources/output/` to `../05_build/output/` | what each stage produced |
| 4 | `../03_mockup-gaps/output/gaps.md` | how many loop rounds, which gaps closed |
| 3 | `../../_config/retro.md` | the retro's sections |
| 3 | `../../_config/citation-rule.md` | the unconfirmed edge cases |

## Process
1. Fill in every section of `_config/retro.md` from what the run produced and from the operator's edits at
   each gate. Name each stage's contract defects: what the contract got wrong or left out.
2. Record the loop: rounds run, gaps opened and closed, headlines rewritten or dropped.
3. Record which citation edge cases (E1 to E5) came up and how they were handled, so the operator can
   confirm or change them.
4. Record which layouts were used, which were missing, and which quality defaults were broken and why.
5. Record how the deck file was produced in `05_build`, so the contract can name it later.
6. Record how the brand was settled in `01_brief-sources` (existing package, operator, search,
   questionnaire), which aspects were hard to find, and whether the saved brand package was complete.
7. Keep Generalizable Lessons free of project, client and person names.

## Outputs
| File | Destination |
| --- | --- |
| `retro.md` | `output/` |

## Verify
- [ ] Every section is filled in, or says "none" with a reason
- [ ] Each stage's Worked / Didn't / Human edits row is filled in
- [ ] Generalizable Lessons contains no names

## Human Check
Read `output/retro.md` and edit in place. Carry contract changes into the template's next iteration.
