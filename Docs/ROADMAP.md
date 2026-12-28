# DSHermes — Decision Gates

The decision to create DSHermes is settled. DIAG concluded that Hermes, as it stands, does not meet the project's needs. G0 does not reopen that decision. The [preliminary dossier](VISION.md) is a working baseline; its statements that launch is conditional on DIAG have been superseded.

## Gates

| Gate | Decision | Evidence expected |
| --- | --- | --- |
| G0 — Vision, scope, and viability | Is the initial scope useful and sustainable enough to begin architecture framing? | Priority workflows, explicit exclusions, major constraints, and risks that could undermine the proposed scope. |
| G1 — Architecture and technology candidates | Which working architecture and technology candidates are worth testing? | Proposed responsibilities and boundaries, credible alternatives, reversible choices, and hypotheses to test at G2. A G1 GO does not lock in technology. |
| G2 — Critical technical feasibility | Should the tested options be retained, revised, or dropped? | Targeted, reproducible experiments with criteria set before execution, results, and limitations. No production development. |
| G3 — Requirements, contracts, and validation strategy | Is the first increment specified well enough to delegate, integrate, and verify? | Requirements and exclusions for that increment, necessary contracts, acceptance criteria, failure scenarios, and a validation strategy. |
| G4 — Development authorization | Does the user authorize implementation of the first increment, and within what limits? | The version approved at G3, authorized scope, residual risks, and stop conditions. G4 is not a second full technical review. |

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

The user approved G0. This clears architecture framing at G1, not production development or a final technology choice.

- **Initial scope:** Personal use first, with no mandatory migration from Hermes or Codex. A basic chat must work without a project, workspace, Kanban, or model-invoked tools. After a normal client shutdown, the user must be able to continue an investigation in the same conversation without restating the objective, findings, or useful references. Crash recovery and automatic cross-chat context transfer are not required for this increment.
- **Model access:** The first increment must support a remote OpenAI offering with included quota and local inference via Strata, independently in separate conversations. Cross-provider delegation is a product goal, not a condition for this increment.
- **Product direction:** Profiles share a functional baseline and may differ in instructions, skills, and permissions. Structured project work is optional. Simple delegation and investigation continuity are reference workflows; a profile does not make an ordinary chat a project. Memory policy and the precise definition of a tool remain open.
- **G1 economic risk:** Before substantial investment, establish that a third-party harness can use the intended remote quota offering through a provider-supported access method without separate per-token billing. OAuth is preferred, not required; another method is valid if it reaches the same offering and billing arrangement. If documentation is inconclusive, prioritize a targeted G2 check before committing to the integration.
- **G1 architecture risk:** Keep the first increment simple without blocking later integration of profiles, tools, and orchestration. Compare what each candidate would need to change to add those capabilities. Avoid both a core rewrite and speculative abstractions. Assess the human cost of maintenance and validation and the risk of provider lock-in.
