# Research status

**Initial repository release: 1 December 2026.** This page describes the evidence available in this repository. Update it when a protocol is frozen, a run is recorded or a result is published, linking to the relevant artifact and revision.

The [programme map](papers/README.md#programme-map) covers five papers and their separate investigations. The protocol and preparation statuses below concern AI-001 unless stated otherwise. The other papers' proposals remain in their linked publications; their absence as protocol files here does not mean they are absent from the programme.

| Item | Status | Evidence |
| --- | --- | --- |
| Founding paper | Conceptual preprint, draft v0.4, 4 November 2026; no assigned DOI for this revision | [Canonical paper](https://research.counterproof.io/paper/agentic-institutions/), [version guide](papers/README.md) |
| AI-001: correction across handovers | Proposed outline v0.1, derived from paper §7; design decisions remain open | [Outline](protocols/AI-001-correction-across-handovers.md) |
| Confirmatory registration | No completed registration filed in this release | [Decisions before running](protocols/AI-001-correction-across-handovers.md) |
| Reproduction package | Preparation requirements published; runnable cases and implementations have not been filed here | [Materials](materials/README.md) |
| Experimental runs and results | No runs or results included in this release | [Results](results/README.md) |
| Earlier paper reviews | Published editorial summary linked; raw model returns are not included here | [Reviews](reviews/README.md) |
| Source integrity | Public source URLs, retrieval date, hashes and a preserved evaluation excerpt | [Sources](sources/README.md) |

The published paper, introduction and v0.4 review note describe a proposed study. Review comments and documentary examples motivate and refine the proposal; they are not results of that proposed comparison.

## Next steps for AI-001

1. Select bounded task families and assemble cases with evidence-grounded, time-appropriate reference judgements.
2. Assign the case-writing, baseline-writing, in-loop authorisation, reference-judgement preparation and outcome-assessment responsibilities; preserve the exposure and separation requirements in the proposal.
3. Implement and pilot the competent simpler baseline and the candidate procedure. Check that the ordinary baseline checks work and that the candidate's actual procedure occurs.
4. Use feasibility evidence to settle practical benefit, harm and cost thresholds, sampling, scoring and uncertainty rules. Keep pilot and development cases out of confirmation.
5. Freeze and publish the protocol, corpus, implementations and configuration before inspecting confirmatory outcomes.
6. Conduct the recorded comparison, publish its evidence and costs, and apply the declared decision rules.

These are preparation steps, not completed milestones or a funded schedule. Contributors can help with a specific step through [Contributing](CONTRIBUTING.md).

## Status labels for future records

- **Proposed:** the question or procedure is being developed.
- **Frozen:** a complete, identified protocol and materials have been fixed before the relevant outcomes are inspected. Record the commit and any separate registration.
- **Running:** an identified execution has begun; record the protocol and configuration it uses.
- **Completed:** execution finished; this alone says nothing about the direction or adequacy of the result.
- **Analysed:** evidence, analysis, costs and decision classification are published together.
- **Amended or superseded:** a dated change explains what it replaces and why; the earlier artifact remains identifiable.

Keep the execution status separate from the conclusion. Continue, stop or redesign, and inconclusive are decisions under the study's stated rules, not synonyms for whether a job finished.
