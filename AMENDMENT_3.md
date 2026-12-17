# Amendment 3: a third checker, and how the sheets are joined

Study: do the statistics and counts posted on ClinicalTrials.gov agree with each other?
Dated 17 December 2026. PROTOCOL.md, AMENDMENT_1.md and AMENDMENT_2.md are not edited. Where they differ, this applies.

## What was known when this was written

- **The raw flag results were known** (see Amendment 1), and so were the post hoc counts made after a review of the results (a wider list of ratio names, a description of the C6 flags and a recount of one denominator).
- **The first two checkers had been sent their items** on 16 December 2026. Whether either had started was not known. The copies they hold were not inspected.
- **No verdict had been returned.** The sheet for the first two checkers held in the study folder had no entry in its verdict column or in any other column left for a checker; its hash is the one recorded in Amendment 1. The sheet for the third checker was blank in the same way. No completed or partly completed sheet was held in the study folder.
- **The third sample was already drawn.** The code, the third sheet and its instructions were prepared on 16 December 2026, after a second review asked for items to be judged twice. This text was written the next day. The third sheet had not been sent to anyone.
- This is therefore a change made after results were seen and after the check had been handed out. It is not a pre-specification.

## Reason

Under Amendment 2 no item is judged by two people, so the reliability of the primary outcome would be unknown.

## Third checker (changes "No item is judged by both" in Amendment 2)

- A third person, not an AI system and not one of the first two, judges a random 30 of the 93 flagged items. Controls are not included.
- Draw: both tiers together, stratified by the two halves of Amendment 2, in proportion to the flagged items in each half (49 and 44 flagged items; largest remainder), giving 16 from items 1 to 57 and 14 from items 58 to 113. Within a half, item numbers are sorted and drawn with `random.Random(f"20261216-A3-half{half}").sample`. Of the 30, 21 are Tier A and 9 Tier B.
- The third sheet copies the drawn rows from the first checkers' blank sheet. It does not add rule identifiers or flag markers.
- The third checker works alone, without seeing the other checkers' answers, and uses the same four verdicts and standards.

## Joining the sheets (`code/join_sheets.py`)

- Checker 1 is assigned items 1 to 57 and checker 2 items 58 to 113. Each sheet may hold all rows or only the checker's own.
- The join stops on an item number that is repeated within a sheet or unknown, a verdict other than 1 to 4, or a record link that differs from the master sheet.
- An assigned item without a verdict is a gap. Nothing is analysed until it is filled.
- A verdict entered outside the checker's assigned half is not used. It is counted and listed.
- The joined verdicts are analysed by the Amendment 1 code (`code/analysis_a1.py`, unchanged), which is run by the join step.

## Disagreement and agreement (`code/agreement.py`)

- The primary estimate uses the verdict of the first checker assigned to each item. The third checker's verdicts never change it. Disagreements are not resolved by discussion.
- Reported: the number of double-judged items with the same answer (confirmed or not), an exact (Clopper-Pearson) 95% interval, Cohen's kappa, and the table of the four verdicts; also by tier and by first checker in the saved output.
- Two sensitivity results: a double-judged item counts as confirmed only if both confirm; and if either does.
- If agreement (confirmed or not) on the double-judged Tier A items is below 80%, the verdicts are described as not reproducible and the primary figure is reported as the range between the two sensitivity results.
- If the third sheet is not returned, the paper says that agreement was not measured.

## Unchanged

Sample, controls, verdict categories, standards, primary outcome, reliability threshold, rules and frozen code.

## Hashes at the time of writing (SHA-256)

| File | Hash |
|---|---|
| code/sample_a3.py | a379a000cca84aa6b5415f21b43f40a30987142dc59067e4b264fe12537c2e00 |
| code/join_sheets.py | 8c6dd0ec4d1492de2858e48e5c66453d822eb66d7aa33162006c80f9e28ff307 |
| code/agreement.py | 5cfee99339671ab33230496b27619349700b838c0583841815e394da306bb3ac |
| code/analysis_a1.py (unchanged) | 83eecd3d00d4ad45126a263f1df5309ccfa88a60581d0ff6d984cd574a65d7bb |
| human_check/human_check_sheet_A3_third.xlsx (blank, not public) | 8cff00fc909778cbd447b6a0529444764d61a0aaeae96e58b7bc5c03d5ddfa91 |
| human_check/INSTRUCTIONS_A3_third.md (not public) | 7a6c87e4c9d07b46d48b7210c3b52de5f6d15642e0f5bde8673f8278e4d10bdd |
| list of the 30 drawn item numbers (not public) | cdae693e13c8b8808f35b8accee73f2ef11064a13fb7a0eb41e119362dfdadff |
| human_check/human_check_sheet_A1.xlsx (blank master, not public) | e9eb0c19edee4d52db5dd7d0faa7f03ff362eec97a6c60dd643bc01fe596b9bf |
