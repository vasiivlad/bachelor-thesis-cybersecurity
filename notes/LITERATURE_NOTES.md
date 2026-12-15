# Literature survey

## What counts as a successful comparison?

A report with twenty alerts can describe one problem twenty times. A shorter report can cover more distinct problems. To compare automated and manual penetration testing, the study needs a shared definition of a case, a reference decision and an explicit rule for counting duplicates.

This is a focused narrative survey. It includes comparative studies, work on how web applications represent policy, two OWASP references and research on evaluation metrics. The papers address different populations and tasks, so pooling their raw counts would be misleading.

## Evidence on manual and automated approaches

### Austin, Holmgreen and Williams (2013) — `austin2013comparison`

The authors compared four approaches across three electronic health record systems. Systematic manual testing identified the most design flaws, while automated penetration testing had the highest yield per hour. The paper also distinguishes static analysis from automated penetration testing. See the abstract and section 6.

**Use.** Keep coverage and effort as separate outcomes. Record whether manual work followed a defined plan or was exploratory. Count confirmed issues common to both methods as well as those unique to each. The results describe older systems and several kinds of flaws, so they cannot settle the access-control question for current web applications.

### Qadir et al. (2025) — `qadir2025comparative`

The authors compared four static and five dynamic tools on 75 web applications. Their results vary with the type of analysis and the risk category. They classified findings using the 2021 OWASP categories.

**Use.** Record the tool version, type of analysis and original category before grouping findings. Check the meaning of older category labels when relating them to the 2025 edition. This study compares tools. It cannot provide a matched manual baseline for this project.

### Zhang et al. (2026) — `zhang2026extracting`

The paper examines database access policies that web applications express indirectly through application logic. It treats the policy implicit in an implementation as an object that can be studied in its own right.

**Use.** Separate what an application currently does from what its owner intended. A rule inferred from existing behaviour may describe a mistake accurately. The reference label therefore needs independent policy evidence. The paper concerns database access and does not cover every form of web authorisation.

## Defining the scope and the reference decision

### Saltzer and Schroeder (1975) — `saltzer1975protection`

Least privilege asks what authority a task needs. Complete mediation asks whether the system checks the relevant access decision consistently. These principles explain why a valid identity alone cannot establish entitlement.

**Use.** Introduce the distinction between identity and permission in the background chapter. A principle gives a reason to ask a question, but a specific policy must supply the answer for each case.

### Hu, Kuhn and Yaga (2017) — `hu2017verification`

NIST distinguishes validating the policy itself from assessing whether a mechanism implements it correctly. An internally consistent policy can still misstate the intended rule.

**Use.** Keep a rationale and policy version with each reference label. Mark unclear policy as unresolved and report how many cases this excludes. Neither the manual reviewer nor an automated report should define the reference by default.

### OWASP Top 10 (2025) — `owasp2025a01`

The broken access control category groups several failures of permission enforcement. Its broad scope provides vocabulary for explaining why these issues matter.

**Use.** Include a case only if an explicit authorisation decision is at stake. Exclude an identity-only failure or a generic alert without an identifiable access rule. The category ranking cannot estimate the prevalence or detection rate in this sample.

### OWASP ASVS 5.0.0 (2025) — `owasp2025asvs`

Chapter V8 states authorisation requirements in a form that supports consistent classification. A broad category and a verification requirement answer different questions.

**Use.** Store the applicable requirement and its version next to the case identifier. Several cases can concern the same requirement. Conversely, several duplicate alerts can describe a single case. Neither requirement count nor alert count is a reliable substitute for the number of cases.

## Interpreting the results

### Saito and Rehmsmeier (2015) — `saito2015precision`

When positive cases are rare, overall accuracy may conceal missed positives. Precision describes the proportion of reported positives that are correct. Recall describes the proportion of actual positives that a method finds.

**Use.** Publish the counts behind both ratios and the balance of positive and negative cases. A fixed report gives one operating point. A precision-recall curve would require scores at several thresholds. If only reported findings are available, the number of missed cases is unknown and recall cannot be calculated.

## What remains open

The comparative studies motivate measuring both effort and overlap. The policy literature explains why neither method can act as the sole judge. A useful application would show where reports disagree, preserve the evidence for the final decision and help reviewers avoid counting the same problem twice. Whether that changes the number of correct decisions within a fixed review period is an empirical question for the thesis.

[Source collection](../literature/SOURCES.md) and [study design](STUDY_DESIGN.md)
