# DSHermes — Decision Gates

Read the [working principles](WORKING_PRINCIPLES.md) before resuming a domain or reviewing a gate.

The decision to create DSHermes is settled. DIAG concluded that Hermes, as it stands, does not meet the project's needs. See the [vision](VISION.md) for the guiding principles.

## Gates

| Gate | Decision | Evidence expected |
| --- | --- | --- |
| G0 — Vision, scope, and viability | Is the project justified and the initial scope sustainable? | Priority workflows, exclusions, constraints and major risks. |
| G1 — Functional specification | What should users be able to do with the finished product? | Product-wide inventory, expected behaviors, constraints, exclusions, open questions and a separate delivery scope. |
| G2 — Architecture | Which architectures and technologies meet these needs and warrant testing? | Responsibilities, boundaries, alternatives, trade-offs and hypotheses for G3. |
| G3 — Technical feasibility | Which options withstand testing? | Targeted, reproducible experiments, predefined criteria, results and limitations. |
| G4 — Development preparation | Can the first increment be delegated, integrated and verified? | Scoped requirements, contracts, acceptance criteria, failure scenarios and validation strategy. |
| G5 — Development authorization | Does the user explicitly authorize implementation, and within what limits? | Version approved at G4, authorized scope, residual risks and stop conditions. Readiness alone is not authorization. |

## G1 — In progress

1. **G1.1 — Complete:** [External constraints](G1/EXTERNAL_CONSTRAINTS.md). Technical checks remain pending at G3.
2. **G1.2 — Functional inventory:** compare Codex, DeepSeek Harness and Hermes domain by domain. Select useful behavior for the target product, not feature parity or delivery order. Inventory capabilities, not detailed policies or mechanisms. Preserve settled decisions; route new behavior questions to G1.3 and technical choices to G2/G3. The earlier 17-domain architecture sketch is deferred to G2.
3. **G1.3 — Behavior:** refine interactions and limits alongside the inventory where useful.
4. **G1.4 — Delivery scope:** prioritize delivery and refine the initial scope against the G0 baseline.
5. **G1.5 — Coverage:** use representative workdays and cross-domain scenarios to find omissions.
   - **G1.5.1 — Harness Engineering survey:** produce an extensive, sourced reference independent of DSHermes. Cover tools, context, feedback and execution loops, orchestration, evaluation, reliability, limitations and antipatterns. Compare research, vendor publications, other open-source harnesses and field reports. Separate established practice, emerging approaches, experiments and disputed claims. Do not select evidence to justify current choices.
   - **G1.5.2 — Reconciliation:** only after the independent survey, compare findings with project decisions. Map supporting evidence, omissions, contradictions, risks, proposed revisions and G2/G3 leads. Keep user arbitration explicit; the survey itself changes no decision.
6. **G1.6 — Review:** after both studies, submit the evidence for an explicit G1 verdict.

**Checkpoint:** [U01 — Conversations](G1/CONVERSATIONS.md), [U02 — Projects and workspaces](G1/PROJECTS.md), [U03 — Agent profiles](G1/PROFILES.md), [U04 — Providers and models](G1/PROVIDERS.md), [U05 — Instructions](G1/INSTRUCTIONS.md), [U06 — Context and memory](G1/CONTEXT_AND_MEMORY.md), [U07 — Tools and skills](G1/TOOLS_AND_SKILLS.md) and [U08 — Permissions](G1/PERMISSIONS.md) closed for inventory. Next: U09 — Delegation and orchestration. See the [glossary](GLOSSARY.md). The [profile and workspace study](G1/PROFILES_AND_WORKSPACES.md) remains OPEN / PARTIAL. Revisit mission targets in U09 and orphaned directories in U15.

**Cross-domain stability (U03):** No configuration change takes effect on an instance during a turn or participation in any active Kanban mission, including waiting. Other instances remain independent. Stop remains available.

Remaining working inventory: U09 delegation and orchestration (including subagents, inter-session communication and Kanban), U10 automation, U11 extensions, U12 supervision and diagnostics, U13 settings, U14 interface and usability, U15 data management.

At each checkpoint, reconcile decisions and explicit deferrals with the issue and Board, check references and repository state, and verify any authorized publication. A missing answer is not approval.

## Technical reconciliation across existing gates

Technical review of the functional inventory is a separate activity, not a new gate. Audit mechanisms where a decision depends on them, rather than investigating every implementation during discovery.

| Phase | Responsibility |
| --- | --- |
| G1 | Record intended behavior and unresolved dependencies separately from implementation hypotheses. |
| G2 | Review documentation and relevant implementations, identify dependencies and compare the evidence against candidate architectures. |
| G3 | Run targeted, representative experiments where uncertainty still affects a decision. |
| G4 | Consolidate technically reconciled requirements and make residual limits explicit before development. |

For each reviewed requirement, retain the original decision and reference, evidence and its scope, rationale and affected domains. Record the outcome: **confirmed** by evidence, **reconciled** with revised behavior preserving the need, **rejected** because constraints, risks or cost outweigh the benefit, or **open** pending specific evidence. Submit proposed revisions and exclusions for explicit user arbitration; technical findings alone do not supersede approved decisions.

## Decision rules

- **GO:** Accept the evidence and decision for the current gate. This does not automatically authorize work on the next gate.
- **Revision:** Specify missing evidence or changes required before resubmission.
- **NO-GO:** Block the proposal under review. This does not automatically cancel DSHermes.

Record the verdict, rationale, supporting evidence, and any conditions. Fix only what the next step requires. Identify constraints and dependencies, favor reversible choices when uncertainty remains, and defer decisions that need later evidence. Reopen a decision only with documented technical justification and an assessment of affected gates and contracts.

## G0 baseline

- A project provides its own `AGENTS.md`; conversations in the same project can select different agent profiles. Hermes BotMode is a usage reference, not a compatibility requirement.
- Changing profiles without recreating a session is preferable, not required. Complexity and maintenance costs must justify it.
- A pilot can assign Kanban work to a worker profile without creating or managing a separate visible worker chat. Internal session mechanics are not prescribed.
- Historical position, superseded by U06: memory and inheritance policy remained open. Per-chat settings with profile defaults are an option, not a requirement.
- No production development is authorized during G0.

## G0 verdict — GO

The user approved G0. The revised sequence preserves this decision and places functional specification before architecture. Production development requires an explicit GO at G5.

- **Initial scope:** Personal use first, with no mandatory migration from Hermes or Codex. A basic chat requires no project, manual workspace setup, Kanban or model-invoked tools. After a normal shutdown, the user must be able to continue an investigation in the same conversation without restating the objective, findings, or useful references. Crash recovery and automatic cross-chat context transfer are not required for this increment.
- **Model access:** The first increment must support a remote OpenAI offering with included quota and local inference via Strata, independently in separate conversations. Cross-provider delegation is a product goal, not a condition for this increment.
- **Product direction:** Profiles share a functional baseline and may differ in instructions, skills, and permissions. Structured project work is optional. Simple delegation and investigation continuity are reference workflows; a profile does not make an ordinary chat a project. U06 now defines memory policy; U07 distinguishes capabilities, profile selection and effective permissions. U08 records permission needs, not proof of enforcement.
- **Economic risk:** Before substantial investment, establish that a third-party harness can use the intended remote quota offering through a provider-supported access method without separate per-token billing. OAuth is preferred, not required; another method is valid if it reaches the same offering and billing arrangement. If documentation is inconclusive, prioritize a targeted G3 check before committing to the integration.
- **G2 architecture risk:** Keep the first increment simple without blocking later integration of profiles, tools, and orchestration. Compare what each candidate would need to change to add those capabilities. Avoid both a core rewrite and speculative abstractions. Assess the human cost of maintenance and validation and the risk of provider lock-in.
