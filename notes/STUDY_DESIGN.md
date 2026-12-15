# Proposed comparison and application

**Question.** On the same independently labelled cases, which access control issues do automated tools and manual testers report, and how much do their findings overlap?

**Application objective.** Assess whether a reviewer who sees a consolidated comparison of both reports makes more correct decisions in the same time than a reviewer who reads the two reports separately.

## Comparable evidence

Use existing anonymised reports with permission to analyse them. Pair results only when the application version, policy and assessment scope match. Record tool versions, reviewer experience and effort when available. Keep each automated tool separate. Distinguish dynamic testing from source analysis.

A case has an anonymous identifier, a policy requirement, an independent reference label and an outcome from each method. Merge duplicate reports of the same underlying issue, retaining their original report identifiers. Record missing coverage separately from an explicit negative decision. Exclude ambiguous labels from the primary analysis and report the exclusion count.

A second reviewer should resolve disputed reference labels from the policy without seeing the method names. If only positive reports exist, describe agreement and confirmed findings. Do not estimate recall without a credible inventory that includes missed issues.

## Worked example with fictional labels

The following example checks the arithmetic. It says nothing about the performance of any real tool or tester. Assume both reports cover ten cases. A through F are confirmed issues. G through J are negative controls.

| Report | Confirmed cases found | False alarms | Misses | Precision | Recall |
|---|---|---|---|---:|---:|
| Automated | A, B, C, D | G | E, F | 4/5 | 4/6 |
| Manual | B, C, E, F | H | A, D | 4/5 | 4/6 |
| Either report | A, B, C, D, E, F | G, H | None | 6/8 | 6/6 |

Both methods have the same precision and recall. Only B and C appear in both sets of confirmed findings. Reading both reports adds two confirmed cases and one false alarm compared with either alone. The six cases found by either method are an upper bound on what a reviewer can recover from those reports alone. Combining reports is a baseline, not evidence that the planned application improves detection.

## Planned evaluation

The offline application will align anonymous case IDs, show disagreements, group duplicates and store each review decision with its rationale. Keep the independent reference labels hidden until scoring. Compare review with and without the application on separate matched batches, alternating the order across reviewers. Use equal time limits. Count confirmed issues retained, false alarms accepted and minutes per correct decision. Report uncertainty at the application level when enough independent applications are available.

If matched reports prove unavailable, restrict the conclusion to a feasibility study on synthetic cases and document the limitation. Confirm the scope, data access and proposed comparison with the advisor before collecting evidence.
