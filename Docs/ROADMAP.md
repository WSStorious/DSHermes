# DSHermes — Decision Gates

The decision to create DSHermes is settled. DIAG concluded that Hermes, as it stands, does not meet the project's needs. G0 does not reopen that decision. The [preliminary dossier](VISION.md) is a working baseline; its statements that launch is conditional on DIAG have been superseded.

## Gates

| Gate | Decision | Evidence expected |
| --- | --- | --- |
| G0 — Vision, scope, and viability | Is the project justified and the initial scope sustainable? | Priority workflows, exclusions, constraints and major risks. |
| G1 — Functional specification | What should users be able to do with the finished product? | Representative scenarios, expected behaviors, priorities, constraints, exclusions and open questions. Detail the first increment and architecture-sensitive needs first. |
| G2 — Architecture | Which architectures and technologies meet these needs and warrant testing? | Responsibilities, boundaries, alternatives, trade-offs and hypotheses for G3. |
| G3 — Technical feasibility | Which options withstand testing? | Targeted, reproducible experiments, predefined criteria, results and limitations. |
| G4 — Development preparation | Can the first increment be delegated, integrated and verified? | Scoped requirements, contracts, acceptance criteria, failure scenarios and validation strategy. |
| G5 — Development authorization | Does the user explicitly authorize implementation, and within what limits? | Version approved at G4, authorized scope, residual risks and stop conditions. Readiness alone is not authorization. |

## Sequencing change

Start G1 with a representative workday, then compare the resulting use cases with Codex, DeepSeek Harness and Hermes to identify gaps, not to copy their feature lists. Retain [G1.1](G1/EXTERNAL_CONSTRAINTS.md) as a preliminary risk assessment. The former G1.2 inventory of 17 domains is a working hypothesis for G2, not a validated architecture or a functional checklist.

## Decision rules

- **GO:** Accept the evidence and decision for the current gate. This does not automatically authorize work on the next gate.
- **Revision:** Specify missing evidence or changes required before resubmission.
- **NO-GO:** Block the proposal under review. This does not automatically cancel DSHermes.

Record the verdict, rationale, supporting evidence, and any conditions. Fix only what the next step requires. Identify constraints and dependencies, favor reversible choices when uncertainty remains, and defer decisions that need later evidence. Reopen a decision only with documented technical justification and an assessment of affected gates and contracts.

## G0 baseline

- A project provides its own `AGENTS.md`; conversations in the same project can select different agent profiles. Hermes BotMode is a usage reference, not a compatibility requirement.
- Changing profiles without recreating a session is preferable, not required. Complexity and maintenance costs must justify it.
- A pilot can assign Kanban work to a worker profile without creating or managing a separate visible worker chat. Internal session mechanics are not prescribed.
- Memory and inheritance policy remain open. Per-chat settings with profile defaults are an option, not a requirement.
- No production development is authorized during G0.

## G0 verdict — GO

The user approved G0. The revised sequence preserves this decision and places functional specification before architecture. Production development requires an explicit GO at G5.

- **Initial scope:** Personal use first, with no mandatory migration from Hermes or Codex. A basic chat must work without a project, workspace, Kanban, or model-invoked tools. After a normal client shutdown, the user must be able to continue an investigation in the same conversation without restating the objective, findings, or useful references. Crash recovery and automatic cross-chat context transfer are not required for this increment.
- **Model access:** The first increment must support a remote OpenAI offering with included quota and local inference via Strata, independently in separate conversations. Cross-provider delegation is a product goal, not a condition for this increment.
- **Product direction:** Profiles share a functional baseline and may differ in instructions, skills, and permissions. Structured project work is optional. Simple delegation and investigation continuity are reference workflows; a profile does not make an ordinary chat a project. Memory policy and the precise definition of a tool remain open.
- **Economic risk:** Before substantial investment, establish that a third-party harness can use the intended remote quota offering through a provider-supported access method without separate per-token billing. OAuth is preferred, not required; another method is valid if it reaches the same offering and billing arrangement. If documentation is inconclusive, prioritize a targeted G3 check before committing to the integration.
- **G2 architecture risk:** Keep the first increment simple without blocking later integration of profiles, tools, and orchestration. Compare what each candidate would need to change to add those capabilities. Avoid both a core rewrite and speculative abstractions. Assess the human cost of maintenance and validation and the risk of provider lock-in.
