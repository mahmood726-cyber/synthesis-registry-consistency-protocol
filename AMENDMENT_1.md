# Amendment 1: how the flags are checked by a person, and how the result is calculated

Study: do the statistics and counts posted on ClinicalTrials.gov agree with each other?
Dated 16 December 2026. PROTOCOL.md (SHA-256 1fed131e342c6adc2a588f4bea4b35c4cf5274bc40531094623613e9d65afb64) is not edited. Where the two differ, this amendment applies.

## What was known when this was written

- **The raw flag results were known.** The rules had been run once, on the snapshot with data time stamp 2026-12-15T10:00:05. At least one Tier A flag was raised in 61 of 48,769 trials, and at least one Tier B flag in 2,283. Flag counts per rule were known, including that R4 raised 116 flags in 16 trials, 99 of them in one.
- **No human verdict existed.** The check sheet drawn under the protocol (89 items) had no entry in its verdict column or in any other column left for the checker when it was inspected on 16 December 2026 before being withdrawn. No adjusted rate or precision had been calculated.
- **Some flagged records had been looked at by AI assistants.** The assistant that ran the study had printed one sampled item for each of eight rules to look for programming errors. An AI review then examined the saved flags, redrew the sample in a copy, and described patterns in them. That review prompted this amendment. Neither gave a verdict.
- This is therefore a change made after results were seen. It is not a pre-specification.

## Reasons

1. The protocol draws flags at random, not trials. All 10 R4 items drawn came from one trial. R4 made up most Tier A flags, so one record could have decided the pooled precision, the reliability threshold and the adjusted rate, and that precision would have been applied to trials nobody had looked at.
2. The interval in protocol section 8 is defective. With made-up verdicts that confirmed every item, the interval did not contain its own point estimate. It also assumes that flags within a trial are independent, which is clearly false.
3. There are only 61 trial-by-rule pairs with a Tier A flag (no trial has flags from two Tier A rules), so all can be checked within the protocol's limit of 140 items.

## Changes

**Sample (replaces "Sample" and the sampling part of "Seed" in section 7).**
- Tier A: one flag in every trial flagged by each Tier A rule: 61 items. Within a trial and rule, flags are sorted by their position in the record and one is drawn with `random.Random(f"20261216-A1-{rule}-{nct}").choice`.
- Tier B: for each Tier B rule, up to 8 flagged trials, drawn from the trial numbers sorted, with `random.Random(f"20261216-A1-{rule}").sample`; then one flag in each as above: 32 items.
- Controls: unchanged, the same 20 as drawn under the protocol.
- Total 113 items (about 3.8 hours at 2 minutes each). Order shuffled with seed 20261217. Python 3.13.13.

**Primary outcome (replaces the adjustment in sections 5 and 8).**
- The share of eligible trials in which the checked Tier A flag is confirmed. Denominator: trials with at least one eligible Tier A check. No precision model, no independence assumption, no simulation.
- No sampling interval is given: every flagged trial is checked.
- Trials with further flags that were not looked at, and whose checked flag is not confirmed, could still hold a confirmed contradiction. The share above is reported with the upper figure that counts them. It does not cover errors the rules cannot detect, or the checker's own error.
- Reported also for analysis rules and count rules separately, and by year, sponsor class and phase.

**Reliability threshold (replaces the pooled-precision rule in section 8).** If fewer than half of the flagged Tier A trials are confirmed, the paper states that the automatic flags are not reliable without review. The number of confirmed trials is still reported, because it no longer depends on rule precision.

**Tier B.** For each rule, the share of the checked trials whose flag is confirmed, with an exact (Clopper-Pearson) 95% interval, scaled to the rule's flagged and eligible trials. It refers to one randomly chosen flag per trial. No adjusted share across all Tier B rules is given.

**Withdrawn:** the 2,000 Beta draws, the Wilson interval per rule, and the adjustment of unchecked flags by rule precision.

**Sensitivity analyses.** "Cannot decide" counted as confirmed; tolerance of half a unit and none (confirmed trials still flagged, with an upper figure that counts trials flagged under the variant and not settled by the check); phase 3 including phase 2/3, and phase 3 alone. R6 with thresholds 0.045 and 0.055 is reported as raw flags only. No Tier B adjusted sensitivity analysis is made.

## Unchanged

Cohort, snapshot, reading of values, rules, thresholds, exclusions, verdict categories, single checker, and the frozen code and mapping (their hashes still match). The new steps are in separate files.

## Hashes at the time of writing (SHA-256)

| File | Hash |
|---|---|
| code/sample_a1.py | 035f9084e2bf6177b12319610dee23d9f1f5146ab13f1ecc3b28e9640bce2021 |
| code/analysis_a1.py | 83eecd3d00d4ad45126a263f1df5309ccfa88a60581d0ff6d984cd574a65d7bb |
| code/rules.py (unchanged) | 9f45df7beb79c0b21983c95749ec0a44a5fb6fea2efc3bbc32cbdb49f281ea94 |
| results/frozen_hashes.txt | 6cf8b08ea8f587ba71c0bcf473d471eed98208b427e3493cdadeb49f5287b68f |
| check sheet, new, before any entry (not public) | e9eb0c19edee4d52db5dd7d0faa7f03ff362eec97a6c60dd643bc01fe596b9bf |
| answer key for the new sheet (not public) | d4a9397cb6bb7352a1f5cb8f6adbe9c1f17598e3804473795c274cc676823df1 |
| check sheet, withdrawn, unused (not public) | 51c7dbb24af18d9392f3d921251e93733a698f2161a8526603feb1d279364782 |
