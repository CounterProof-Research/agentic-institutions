# Agentic Institutions

**How can people and successive AI agents learn from earlier work, correct mistakes and carry useful knowledge forward?**

This repository makes the Agentic Institutions programme's proposals, tests and corrections publicly inspectable. Its purpose is to help people conduct, reproduce and improve practical experiments with human and artificial intelligence.

An agentic institution is a lasting arrangement of people, AI systems, roles, rules, tools and records. Saving a conversation is one part of continuity. The practical question is whether a later person or agent can find the relevant evidence, use a correction appropriately and challenge an inherited decision when circumstances change.

The programme asks how error detection, correction, handling, documentation and prevention can improve that work over time. Those arrangements must be tested: their value depends on better decisions and useful outcomes, with their costs counted.

## Start here

- [Plain-language introduction](https://agenticinstitutions.com/introduction/) — the problem, first principles and proposed first test.
- [Research status](STATUS.md) — what this repository currently contains and what remains to be done.
- [Programme map: five papers and their proposed investigations](papers/README.md#programme-map) — the founding study, clinical handovers, clinical report adjudication, health research, and settlements and payments.
- [AI-001: can a correction improve the next handover?](protocols/AI-001-correction-across-handovers.md) — the first outline filed here, derived from the founding paper; software maintenance is its primary setting.
- [Papers and context](papers/README.md) — source versions, connected questions, sibling programmes and background reading.

## What is here

| Area | Purpose | Initial contents |
| --- | --- | --- |
| [Protocols](protocols/README.md) | State the question, comparison, measures and decision rules before testing | One proposed study outline, with the remaining design decisions identified |
| [Materials](materials/README.md) | Supply the cases, instructions and tools needed to repeat a study | Requirements for the first reproducible study package |
| [Results](results/README.md) | Preserve observations, analysis, costs and conclusions | Reporting guide; no experimental results in this initial release |
| [Reviews](reviews/README.md) | Connect criticism to the version examined and the author's response | Link to the existing public v0.4 editorial review note |
| [Corrections](corrections/README.md) | Make changes to claims and evidence traceable | Correction procedure and initial publication entry |
| [Sources](sources/README.md) | Identify the public material used to prepare this repository | An excerpt of the founding paper's evaluation proposal, source metadata and file hashes |

## AI-001 within the wider programme

The repository begins with one outline from the founding paper's §7. The programme also includes separate proposals for clinical work, health research and agent payments, introduced in the [programme map](papers/README.md#programme-map). AI-001's handovers are between successive people or AI agents working on a task; it is distinct from *Correction Across Clinical Handovers*.

Suppose a team corrects a mistake and saves the evidence. A new person or agent later faces a related decision. Does a structured correction procedure help them use that lesson better than dated notes, linked corrections and ordinary source checks already would?

The proposed first study holds the model and harness fixed and compares those arrangements across repeated handovers. In its main controlled comparison, both receive the same substantive evidence and history. It measures appropriate use of corrections, harmful revisions, task outcomes and the work required. The [outline](protocols/AI-001-correction-across-handovers.md) identifies the conditions that still need to be fixed before a confirmatory run.

**Initial status, 1 December 2026:** this release organises the published proposal for further development. It contains no completed experiment, experimental dataset or empirical result. The outline is not a preregistration. The [status page](STATUS.md) records that boundary and the next steps.

## Take part

We welcome concrete ways to develop and test any of the programme's proposals: suitable cases with checkable answers, improvements to a simpler baseline, clearer measures, implementation help, replication and reasoned objections. Identify the paper or protocol concerned. A useful contribution explains what it would change and how that change could be checked. See [Contributing](CONTRIBUTING.md).

Results that support, challenge or leave a proposal unresolved all belong in the record. A test can justify continuing, revising a procedure or asking a more precise question. Keeping the evidence usable is part of the work.

## Reading the evidence

Each study should distinguish a draft proposal, a frozen protocol, an actual run and an analysed result. A reviewer's agreement is a review record. A file hash checks that particular bytes match a record. The experiment and its reference evidence support the substantive conclusion; readers should be able to inspect each of these separately.

The [source checks](sources/README.md#checking-the-excerpt-files) use standard tools. They do not certify the study design or its effectiveness. This repository does not yet operate a Bitcoin-anchored closure log.

## Responsibility and reuse

The programme is led by **Luuk Joseph Soons** and published through **CounterProof Research**. Contact: **[info@counterproof.io](mailto:info@counterproof.io)**.

The initial repository documentation and source extraction were prepared with Codex assistance. Human publication responsibility remains with the programme's author. This preparation is distinct from the paper's earlier editorial reviews.

Original written material © 2026 Luuk Joseph Soons, licensed under [CC BY 4.0](LICENSE.md). Linked works and separately credited material retain their own notices. The repository has no assigned DOI; a paper's version-specific DOI identifies that paper version.

[Programme website](https://agenticinstitutions.com/) · [CounterProof Research](https://research.counterproof.io/) · [Research questions](https://agenticinstitutions.com/open-questions/)
