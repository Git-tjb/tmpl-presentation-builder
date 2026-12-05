# Stage 05: Writing Check

**Purpose:** Remove wording that reads as machine-written or vague, without changing a single fact,
number or citation. Vocabulary and rhythm only; structure and argument were settled earlier.

## Inputs
| Layer | Path | Use |
| --- | --- | --- |
| 4 | `../04_fill/output/deck-content.md` | the content to edit |
| 3 | `references/writing-check.md` | the tells to look for and how to fix them |
| 3 | `../../_config/quality-guidelines.md` | specific-text section and Q6 |
| 3 | `../../_config/citation-rule.md` | what must not change |

## Process
1. Copy `deck-content.md` to `output/` and edit the copy, slide by slide: headlines, block text, speaker
   notes. Leave chart data tables, footers and placeholders untouched.
2. Apply the checks in the reference. Where a line is vague and the fix needs a number or fact the content
   does not already have, do not add one: mark the line `[vague: needs ...]` and log it.
3. Log every change in `writing-check-log.md`: slide, before, after, which check.
4. Compare the edited copy with the input: every number, superscript, footer line and placeholder must be
   identical. Record the result of that comparison in the log.

## Outputs
| File | Destination |
| --- | --- |
| `deck-content.md` | `output/` (edited copy) |
| `writing-check-log.md` | `output/` |

## Verify
- [ ] Numbers, superscripts, footers and placeholders are identical to the input
- [ ] No headline lost its claim; each is still a full sentence an audience could disagree with
- [ ] No prompt word from the quality guidelines remains without a noun or number behind it, or a log note
- [ ] Every change is logged

## Human Check
Read the log. Revert any edit that changed meaning or flattened the voice. Edit in place before
`06_build`.
