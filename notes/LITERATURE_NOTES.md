# Literature survey

The [research gap](RESEARCH_GAP.md) compares the closest studies. The [source index](../literature/SOURCES.md) links each paper to its publication and full text where available.

## What counts as a successful comparison?

A report with twenty alerts can describe one problem twenty times. A shorter report can cover more distinct problems. To compare automated and manual penetration testing, the study needs a shared definition of a case, a reference decision and an explicit rule for counting duplicates.

This is a focused narrative survey. It includes comparative studies, work on how web applications represent policy, two OWASP references and research on evaluation metrics. The papers address different populations and tasks, so pooling their raw counts would be misleading.

## Comparisons of methods

### Austin, Holmgreen and Williams (2013) — `austin2013comparison`

The authors compared four approaches across three electronic health record systems. Systematic manual testing identified the most design flaws, while automated penetration testing had the highest yield per hour. The paper also distinguishes static analysis from automated penetration testing. See the article abstract.

**Use.** Keep coverage and effort as separate outcomes. Record whether manual work followed a defined plan or was exploratory. Count confirmed issues common to both methods as well as those unique to each. The results describe older systems and several kinds of flaws, so they cannot settle the access-control question for current web applications.

### Elder et al. (2022) — `elder2022comparison`

The OpenMRS study compares four approaches on one application. Table 5 of the [open manuscript](https://arxiv.org/pdf/2208.01595#page=35) separates repeated observations from distinct findings and reports the number unique to each approach. Table 6 includes an A01 row for broken access control. The authors also report how consistently reviewers classified alerts in section 12.1.1.1.

**Use.** This is the closest precedent for the first thesis question. Austin et al. report the highest hourly yield for automated penetration testing. In the OpenMRS study the manual approaches were competitive or better on this measure. Differences in setting and how effort is counted make a universal ranking difficult to justify. Neither the total observed by all methods nor the number in a category establishes how many cases everyone missed. Cite the published study once and use the manuscript for the table numbers.

### Qadir et al. (2025) — `qadir2025comparative`

The authors compared four static and five dynamic tools on 75 web applications. Their results vary with the type of analysis and the risk category. They classified findings using the 2021 OWASP categories.

**Use.** Record the tool version, type of analysis and original category before grouping findings. Check the meaning of older category labels when relating them to the 2025 edition. This study compares tools. It cannot provide a matched manual baseline for this project.

## Human decisions and review interfaces

### Jaferian, Rashtian and Beznosov (2014) — `jaferian2014authorize`

In a study involving 340 people, AuthzMap brought employment history and permissions together. Participants were more efficient in five of seven scenarios. One task showed an accuracy gain and another a loss. Section 7.1.2 discusses how earlier tasks may have affected later judgments.

**Use.** An integrated view can change which facts attract attention. Give each reviewer different cases in each condition and vary which condition comes first. The authors studied organisational permission reviews, so their results cannot predict the benefit for paired reports.

### Baumer et al. (2024) — `baumer2024nudges`

The authors interviewed ten experts and studied 102 participants in three groups. In Table 3, mean review times were 26 minutes with no default, 19 with acceptance preselected and 21 with rejection preselected. The authors found no statistically significant effect on overall decision quality. This leaves uncertainty about the size of any quality difference.

**Use.** Start each case without a selected answer. Report correct decisions and false acceptances alongside elapsed time. The experiment concerns preselected choices, so the times cannot be used to forecast savings from a different layout.

### Reeder et al. (2011) — `reeder2011model`

The authors changed how conflicting permission rules were resolved while using a common interface. Among 54 participants, accuracy differed significantly on five of six policy-authoring tasks. The experiment shows how the meaning of a rule can influence an apparent usability result.

**Use.** Give both groups identical wording for exceptions and rule priority. A change to the meaning of a policy would prevent the comparison from isolating the effect of presentation. The original task involved writing policies, while the proposed task involves interpreting them.

### Fernandez et al. (2023) — `fernandez2023collaboration`

This survey compares how tools represent and support work on access policies. It identifies communication difficulties between the people who define policy and those who implement it. A technical representation may obscure the decision a policy owner meant to express.

**Use.** Include a plain-language statement of the applicable rule alongside the source reference in both conditions. Policy visualisation and comparison have substantial prior work. The contribution would depend on measured review outcomes.

### Tahaei et al. (2021) — `tahaei2021notifications`

In an experiment with 132 participants, people evaluated guidance from static analysis tools and selected corrections for four examples. Participants liked parts of the guidance, yet most in each group made at least one error. Familiarity and experience also mattered.

**Use.** Ask about ease of use only after recording the actual decisions. Keep self-reported confidence separate from correctness and describe relevant reviewer experience. This study concerns developer comprehension, so it provides indirect evidence for a report review task.

## Scope and independent policy evidence

### Saltzer and Schroeder (1975) — `saltzer1975protection`

Least privilege asks what authority a task needs. Complete mediation asks whether the system checks the relevant access decision consistently. These principles explain why a valid identity alone cannot establish entitlement.

**Use.** Introduce the distinction between identity and permission in the background chapter. A principle gives a reason to ask a question, but a specific policy must supply the answer for each case.

### Hu et al. (2014, updated 2019) — `hu2014abac`

NIST SP 800-162 describes how a decision can depend on attributes of the person, the resource, the action and the surrounding circumstances. The same person and record can therefore be associated with different legitimate decisions at different times.

**Use.** Require the same policy version and relevant context before treating two judgments as a pair. In the fictional tutor example, an expired assignment changes the decision. SP 800-162 describes the context. SP 800-192 addresses the separate question of whether the rule itself is valid.

### Hu, Kuhn and Yaga (2017) — `hu2017verification`

NIST distinguishes validating the policy itself from assessing whether a mechanism implements it correctly. An internally consistent policy can still misstate the intended rule.

**Use.** Keep a rationale and policy version with each reference label. Mark unclear policy as unresolved and report how many cases this excludes. Neither the manual reviewer nor an automated report should define the reference by default.

### Zhang et al. (2026) — `zhang2026extracting`

The paper examines database access policies that web applications express indirectly through application logic. It treats the policy implicit in an implementation as an object that can be studied in its own right.

**Use.** Separate what an application currently does from what its owner intended. A rule inferred from existing behaviour may describe a mistake accurately. The reference label therefore needs independent policy evidence. The paper concerns database access and does not cover every form of web authorisation.

### OWASP Top 10 (2025) — `owasp2025a01`

The broken access control category groups several failures of permission enforcement. Its broad scope provides vocabulary for explaining why these issues matter.

**Use.** Include a case only if an explicit authorisation decision is at stake. Exclude an identity-only failure or a generic alert without an identifiable access rule. The category ranking cannot estimate the prevalence or detection rate in this sample.

### OWASP ASVS 5.0.0 (2025) — `owasp2025asvs`

Chapter V8 states authorisation requirements in a form that supports consistent classification. A broad category and a verification requirement answer different questions.

**Use.** Store the applicable requirement and its version next to the case identifier. Several cases can concern the same requirement. Conversely, several duplicate alerts can describe a single case. Neither requirement count nor alert count is a reliable substitute for the number of cases.

## Measuring outcomes

### Saito and Rehmsmeier (2015) — `saito2015precision`

When positive cases are rare, overall accuracy may conceal missed positives. Precision describes the proportion of reported positives that are correct. Recall describes the proportion of actual positives that a method finds.

**Use.** Publish the counts behind both ratios and the balance of positive and negative cases. A fixed report gives one operating point. A precision-recall curve would require scores at several thresholds. If only reported findings are available, the number of missed cases is unknown and recall cannot be calculated.

### Kottner et al. (2011) — `kottner2011grras`

The GRRAS paper proposes 15 reporting items for reliability and agreement studies. Its clinical setting differs from this thesis, but it raises a useful question about how much the assessment depends on who supplies the labels.

**Use.** Describe how cases and reviewers were chosen and what they saw. Save independent initial judgments before resolving differences. Publish the number of disagreements, the number resolved and those still uncertain. Two people can agree while sharing the same mistaken assumption. Agreement alone cannot establish policy correctness.

[Research gap](RESEARCH_GAP.md) · [Study design](STUDY_DESIGN.md) · [Bibliography](../references.bib)
