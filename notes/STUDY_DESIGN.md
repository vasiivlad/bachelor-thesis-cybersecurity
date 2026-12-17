# Proposed comparison and application

**Comparison of reports.** How many independently confirmed access control issues appear in each set of reports and how many appear in both?

**Proposed application study.** On cases where the reports explicitly disagree, does presenting their evidence together help reviewers reach more correct decisions in the same time? See the [closest prior studies](RESEARCH_GAP.md).

## Comparable evidence

Use existing anonymised reports with permission to analyse them. Pair results only when the application version, policy and assessment scope match. Record tool versions, reviewer experience and effort when available. Keep each automated tool separate. Distinguish dynamic testing from source analysis.

A case has an anonymous identifier, a policy requirement, an independent reference label and an outcome from each method. Merge duplicate reports of the same underlying issue, retaining their original report identifiers. Record missing coverage separately from an explicit negative decision. Exclude ambiguous labels from the primary analysis and report the exclusion count.

If only positive reports exist, describe the overlap between the reported findings and how many have independent support. Do not estimate recall without a credible inventory that includes missed issues.

## Worked example with fictional labels

The following example checks the arithmetic. It says nothing about the performance of any real tool or tester. Assume both reports cover ten cases. A through F are confirmed issues. G through J are negative controls.

| Report | Confirmed cases found | False alarms | Misses | Precision | Recall |
|---|---|---|---|---:|---:|
| Automated | A, B, C, D | G | E, F | 4/5 | 4/6 |
| Manual | B, C, E, F | H | A, D | 4/5 | 4/6 |
| Either report | A, B, C, D, E, F | G, H | None | 6/8 | 6/6 |

Both methods have the same precision and recall. Only B and C appear in both sets of confirmed findings. Reading both reports adds two confirmed cases and one false alarm compared with either alone. The six cases found by either method are an upper bound on what a reviewer can recover from those reports alone. Combining reports is a baseline, not evidence that the planned application improves detection.

## What qualifies as disagreement?

Two reports must describe the same decision under the same policy and circumstances. If both express a judgment and only one calls the case a policy violation, they disagree. If one says nothing, the case is unpaired. The example above shows overlap. A list of findings alone cannot tell which omitted cases received an explicit negative judgment.

## Planned evaluation of the review application

1. **Prepare the reference.** Two people independently judge each case using the written policy and an anonymised record of the decision, without knowing either report’s conclusion. Keep their initial labels. Resolve differences against the policy, document the reason and exclude unresolved cases before scoring. The people who prepare these labels should be separate from the study participants.
2. **Hold the evidence constant.** Provide the same two reports and policy text in both conditions. In one, readers consult the reports separately. In the other, an offline application puts the two accounts next to each other for each case. Use identical wording, no suggested verdict and the same response options. Hide the reference decisions.
3. **Balance the sessions.** Prepare two different batches with the same number of disputed cases and a similar mix of reference decisions and difficulty. Each participant uses both formats on different batches with an equal time limit. Rotate which format and batch come first. Across participants, each batch should appear in both formats. No participant should see a case twice.
4. **Count outcomes.** For each participant, divide correct decisions by all assigned disputed cases in each format. Include unfinished cases in the denominator and show their count separately. Compare the two proportions within each participant. Report incorrect acceptances, incorrect rejections and time alongside the primary outcome. Keep raw counts visible when the sample is small.

For a fictional batch of ten disputes, six correct, one wrong and three unfinished give a score of 6/10. Reporting 6/7 alone hides the unfinished work. A second format with seven correct and three wrong would score 7/10, but it also produces two additional wrong decisions. The error counts matter even when the primary score improves.

## Limits on the conclusion

With positive lists alone, describe overlap and the share of reported claims supported by policy. The disagreement study requires explicit paired judgments. Without suitable records, a fictional dataset could support a demonstration of the interface, subject to adviser approval. Without independent reviewers, the project could describe feasibility but would lack evidence of a benefit to other people. No personal records or confidential reports belong in this public repository.
