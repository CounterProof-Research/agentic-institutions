# AI-001 — Can a correction improve the next handover?

**Status:** proposed protocol outline; no experiment reported.

**Outline version:** v0.1 · **Date:** 1 December 2026.

**Basis:** the founding paper *Agentic Institutions*, draft v0.4, [§7, Proposed evaluation](https://research.counterproof.io/paper/agentic-institutions/#7-proposed-evaluation); [local source excerpt](../sources/agentic-institutions-v0.4-section-7.md). This outline is distinct from paper v0.4 and has no DOI. See [programme status](../STATUS.md).

**Place in the programme:** this is the first outline filed in this repository. A *handover* here means passing work and its records to a later person or AI agent; software maintenance is the primary setting. It is distinct from the separate paper [Correction Across Clinical Handovers](https://agenticinstitutions.com/papers/correction-across-clinical-handovers/). See the [programme map](../papers/README.md#programme-map) for the other papers and proposed investigations.

## Question and scope

Does a structured correction procedure improve later decisions beyond competent, simpler archive repair and checking, at a worthwhile cost?

Hold model and harness fixed across handovers. Use human-authored, non-sensitive dossiers with an initial position and evidence transitions: justified corrections, mistaken correction requests, partial retractions, changed applicability, unchanged valid constraints and unresolved disputes. Software maintenance is primary; research-account cases are secondary, reported separately. Use explicit specifications and executable checks where appropriate; passing checks cannot establish specification completeness or product usefulness.

## Comparisons

| Condition | Arrangement |
| --- | --- |
| A — fresh context | Current task materials without the earlier archive. |
| B — archival retrieval | Current task plus retained evidence and earlier records. |
| C — competent simple repair | Dated notes, correction annotations, supersession links and current/historical status; general checking of sources, scope, conflicts and currency. |
| D — candidate procedure | C's checking instruction and resources, plus the structured correction record and admission, challenge and revision procedure in the paper's §5. |

**D versus C is primary.** A and B contextualise history and checking. C may keep notes and request human help within common allowances. Pilot work must establish C's checking competence and D's actual procedure, beyond field completion. Define manipulation checks for record construction, challenge and disposition before confirmatory outcomes are seen. Freeze and publish both implementations before inspecting confirmatory outcomes.

## Two stages and fair inputs

In the **controlled handover stage**, C and D receive identical source evidence, retrieval candidates and substantive history. Dispositions, authority labels, dates, dependencies and qualifications must appear explicitly in both, with identical mappings and ambiguity resolution: prose/status links for C, structured records for D. Identify record preparers, equivalence checkers and their permitted access; resolve discrepancies and document exclusions before freezing. This tests using fixed content, not whether an institution produced it well.

In the **evolving-record stage**, external evidence follows the same schedule, while each condition maintains its own records. Histories and retrieval candidates may diverge; neither may change the common corpus. Log external evidence, participant inference and human adjudication separately. Retain actual proposals, human decisions and time spent; model enactment cannot substitute for human approval. This stage is exploratory and cannot alone justify Continue.

Provide sufficient context for common content; match checking-call, tool and human-intervention allowances. Remove one-sided substantive human judgements from the controlled contrast or study them separately. Count dependency preparation for both conditions. Report actual tokens, elapsed time, tools and human preparation, adjudication and maintenance effort. The evolving stage needs a planned adjudication ledger and sensitivity analyses; that ledger cannot isolate human input's causal effect. Do not spend merely to exhaust allowances.

## Preparation and assessment

Freeze a case guide before the experiment-specific schema. Recruit dossier authors outside the practice who have not seen the schema or §5 candidate fields. Screen declared prior exposure before case assignment or disclosure; use a task-level brief omitting those fields. Preserve the disclosure sequence until dossiers freeze. C's author also declares exposure and writes the checking instruction before seeing those fields; preserve this version and identify later schema-informed revisions. Declarations do not prove non-exposure; specify treatment of discovered exposure.

Prepare evidence-grounded reference decisions before viewing treatment outputs, using only evidence available at each episode. Distinguish historical from current questions. Separate in-loop authorisers from reference preparers; an assessor outside D's design examines the rubric and held-out cases. Report role overlaps and affiliations. A second human examines ambiguous cases and a sample of others. Retain disagreements; revise mistaken references and rescore every affected condition consistently.

Randomise execution order. Assess conclusions and actions after removing condition labels and schema formatting while preserving assertions and qualifications. Retain originals and audit the transformation; disclose residual clues to condition identity. Keep action traces separate from model self-explanations. Score executable checks separately.

## Outcomes and measurement

The primary outcome is the proportion of **eligible later decisions using the relevant correction appropriately**, including scope and uncertainty. Define opportunities and applicable requirements for applicability, conclusion and action in advance. Mentioning a correction is insufficient; defensible alternatives remain acceptable.

Report separately: corrected-error recurrence; false reversal; justified challenge and false deference to inherited dispositions; inappropriate transfer; retention of supported minority objections and justified rejection of unsupported ones; warranted uncertainty; independently checkable task success; traceability and inspection effort; and admission, retrieval, interpretation, disposition or action failures. Include misleading authority labels, incorrect dispositions and incomplete or mistaken dependencies; connected conclusions need not all become invalid. Separate transition types and task families.

Unresolved scoring transformations are measurement failures: retain eligible decisions in the denominator, with no demonstrated success in the numerator, without calling the decision wrong. Report counts, rates and causes. Pre-specify D-minus-C sensitivity bounds assigning unresolved failures in favour of each condition in turn, retaining denominators and aggregation. If bounds plus sampling uncertainty change the decision classification, the comparison is Inconclusive on measurement grounds.

## Analysis, decisions and contributions

Hold whole task families out of development. Cluster analysis by dossier; repeated runs do not create independent cases. Plan paired case-level comparisons and dossier-level uncertainty before confirmation.

Numerical thresholds remain unassigned. A feasibility pilot can inform the smallest worthwhile gain, false-reversal limit, cost ceiling, sample size and uncertainty rule; exclude pilot cases from confirmation. For the controlled contrast: **Continue** requires worthwhile benefit within harm and cost limits; **Stop or redesign** follows insufficient practical benefit, unacceptable erroneous revisions or documentation gains without improved decisions; **Inconclusive** applies when uncertainty or execution defects, including failed manipulation checks, prevent a discriminating result.

Before registration, contributors must settle the corpus, author/exposure rules, model and harness identifiers, implementations, equivalence and manipulation checks, eligibility and scoring, human roles, measurement handling, costs, statistical plan and decision thresholds. Justify any additional comparator as a distinct question.

Contribute an issue specifying an open decision and proposed resolution with rationale, or a pull request. Offer public, non-sensitive development cases separately from held-out material. Next: a concrete pilot proposal and protocol revision for registration.
