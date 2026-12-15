# Automated vs. Manual Detection of Access Control Vulnerabilities in Web Applications

How effectively do existing automated penetration testing tools detect broken access control compared with manual penetration testing? The second goal is to develop an application that helps reviewers recognise findings one method may miss.

## Literature survey

The [collection of eight sources](literature/SOURCES.md) includes research papers, standards and their publication links. The [literature notes](notes/LITERATURE_NOTES.md) explain what each source contributes and where the evidence falls short. The [BibTeX bibliography](references.bib) covers all eight sources.

The studies distinguish finding more issues from finding them faster. An automated report and a manual report may also have the same number of confirmed findings but identify different cases. This makes overlap a central part of the comparison.

## Proposed study

Compare anonymised results from both methods on the same set of cases. Use an independently reviewed reference for the expected decisions. Report coverage and false alarms separately. The proposed application would reconcile the reports, highlight disagreements and record the reviewer’s decision. A separate comparison with and without this assistance would measure its value.

The [study design](notes/STUDY_DESIGN.md) includes an illustrative example. The example uses fictional labels. The empirical comparison remains open.

The [initial survey](archive/initial-survey/README.md) preserves the earlier exploration of other cybersecurity topics. It has a separate bibliography.
