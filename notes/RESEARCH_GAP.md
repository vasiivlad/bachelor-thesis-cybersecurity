# How much of the question has already been studied?

**The broad comparison has clear precedents.** Even limiting it to broken access control would leave substantial overlap with published work. The strongest reason to continue is the opportunity to evaluate a specific review decision under controlled conditions.

## Closest studies

| Prior evidence | Where it overlaps with the thesis | What the proposed study would change |
|---|---|---|
| [Austin, Holmgreen and Williams (2013)](https://doi.org/10.1016/j.infsof.2012.11.007), three health record systems | Method comparisons, distinct findings and effort per hour already have a precedent. | Describe the overlap in existing reports as background. Separate the time spent producing them from the time spent reading them. |
| [Elder et al. (2022)](https://arxiv.org/pdf/2208.01595#page=35), OpenMRS | Table 5 includes findings unique to each technique. Table 6 breaks out broken access control. Section 12.1.1.1 also considers reviewer agreement. | Hold the evidence fixed and vary how reviewers see the two accounts of each case. Agreement with a policy reference is the outcome of interest. |
| [Qadir et al. (2025)](../literature/pdfs/Qadir-et-al-2025.pdf), 75 web applications | The study compares automated results by risk category. | A second automated tool cannot stand in for the human report. A category total cannot tell us whether two sources describe the same case. |
| [Fernandez et al. (2023)](../literature/pdfs/Fernandez-et-al-2023.pdf), survey of policy tools | Policy comparison, visualisation and collaboration already feature in the literature. | Treat a consolidated view as a design choice whose benefit needs evidence. |
| [Jaferian et al. (2014)](https://www.usenix.org/conference/soups2014/proceedings/presentation/jaferian), 340 participants | Bringing context together improved efficiency in five of seven scenarios. Accuracy improved in one task and suffered in another. | Study the narrower task of reconciling reports. Give both groups exactly the same policy context. |
| [Baumer et al. (2024)](https://www.usenix.org/conference/soups2024/presentation/baumer), 102 participants | Defaults influenced decisions and time without a statistically significant overall quality gain. | Avoid preselected answers. Record which decisions were right, wrong or unfinished at the deadline. |

The closest methodological precedent is Elder et al. The closest interface precedent is Jaferian et al. Their units of analysis differ. One counts findings from several approaches, while the other measures how people perform tasks involving permissions. Adding the first study’s counts to the second study’s accuracy figures would have no useful interpretation.

## Proposed contribution

> When two existing reports give different explicit judgments about the same web authorisation case, does grouping their evidence by case help reviewers reach more correct decisions in a fixed time?

For example, consider a fictional university policy under which a tutor may see a grade only during an active assignment. Two reports may describe the same tutor and course on different dates. A reviewer needs the date to decide whether these accounts conflict at all. The example illustrates why the records must refer to the same policy and time before they can be compared.

The [planned study](STUDY_DESIGN.md) separates three possible results. A reviewer might finish more cases, make fewer wrong decisions, or both. If a reader finishes more cases but also accepts more incorrect claims, the trade-off should be visible. A small or inconclusive result would still document which part of the task caused difficulty.

## What can be claimed now?

The studies reviewed here do not establish the effect of this exact comparison on disputed web authorisation cases. This is a **candidate research question**. A focused search cannot establish that no equivalent study exists. The proposed application would organise existing evidence. A study of its interface could support a claim about review quality, but it could not establish that the original reports were exhaustive.

Before committing to the empirical scope, confirm whether there are paired, anonymised reports with explicit decisions, a separate policy reference and permission for academic use. If the records list only positive findings, silence cannot establish disagreement. A fictional exercise could demonstrate feasibility, subject to adviser agreement. It could not establish real-world performance.

## How the literature was selected

The 18 December 2026 update extended the original eight sources through a targeted English-language web search. Searches combined terms such as `OpenMRS`, `manual`, `automated`, `access control`, `overlap`, `access reviews`, `user study`, `accuracy`, `policy comparison` and `reviewer agreement`. The search also followed paper titles to publisher records, author manuscripts, NIST and USENIX proceedings.

Priority went to studies comparing methods on the same system, experiments measuring human decisions and references that clarify the definition of a case or the quality of its label. Papers about policy authoring, permission reviews or developer notifications are marked as related evidence. Product claims and tutorials were excluded. The published record and open manuscript of the same study count once. This narrative review has no exhaustive database search or pooled effect estimate.

[Source notes](LITERATURE_NOTES.md) · [Full bibliography](../references.bib)
