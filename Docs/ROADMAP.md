# DSHermes — Decision Gates

Read the [working principles](WORKING_PRINCIPLES.md) before resuming a domain or reviewing a gate.

The decision to create DSHermes is settled. DIAG concluded that Hermes, as it stands, does not meet the project's needs. See the [vision](VISION.md) for the guiding principles.

## Common path — G0 to G3

**Approved roadmap, not a strategy selection.** G0 passed. G1 is in progress. Both options must be qualified before the user decides at G3. Neither branch is active. No production work is authorized.

[Open the full-size diagram](ROADMAP.svg)

![Shared inventory and comparative qualification, then an independent DSH-based block cycle or a greenfield release cycle](ROADMAP.svg)

| Gate | Decision | Evidence expected |
| --- | --- | --- |
| G0 — Vision | Why build DSHermes? | User needs, initial constraints and guiding principles. |
| G1 — Functional inventory | What should the finished product let the user do? | Validated inventory, exclusions, UML use cases and coverage evidence. Not a delivery promise. |
| G2 — Comparative study | How do the two strategies compare on paper? | Comparable hypotheses and a paired test plan. No preferred solution. |
| G3 — Qualification and verdict | Is either strategy sustainable in practice? | Experiments on both options, measured effort, uncertainties, risks and explicit user verdict. |

## G1 — In progress

1. **G1.1 — Complete:** [External constraints](G1/EXTERNAL_CONSTRAINTS.md). Technical checks remain pending at G3.
2. **G1.2 — Inventory:** identify user-facing capabilities and check internal consistency. No systematic cross-harness comparison during inventory. Keep existing decisions. Do not elicit detailed policies, implementation choices or release priorities. Record unresolved details for evidence review or later design.
3. **G1.3 — [UML use case modeling and functional coverage](G1/USE_CASES/README.md):** after U15, identify actors and interactions, group capabilities by goal and model relationships and dependencies. Document nominal, alternative and failure scenarios. Use representative workdays to uncover gaps, duplication and contradictions. Deliver editable PlantUML diagrams with SVG renders, case descriptions, bidirectional traceability and an open-questions register. Keep this independent of architecture and implementation strategy.
4. **G1.4 — Verdict:** require explicit user validation of the G1.3 deliverables before requesting closure of G1. No transition to G2 before both validations. Acceptance neither selects a strategy nor authorizes experiments or implementation.

**Checkpoint:** [U01 — Conversations](G1/CONVERSATIONS.md), [U02 — Projects and workspaces](G1/PROJECTS.md), [U03 — Agent profiles](G1/PROFILES.md), [U04 — Providers and models](G1/PROVIDERS.md), [U05 — Instructions](G1/INSTRUCTIONS.md), [U06 — Context and memory](G1/CONTEXT_AND_MEMORY.md), [U07 — Tools and skills](G1/TOOLS_AND_SKILLS.md), [U08 — Permissions](G1/PERMISSIONS.md), [U09 — Delegation and orchestration](G1/DELEGATION.md) and [U10 — Automation](G1/AUTOMATION.md) closed for inventory. [U11–U15 and R01–R11](G1/INVENTORY_U11_U15.md) complete the inventory. See the [glossary](GLOSSARY.md). The [profile and workspace study](G1/PROFILES_AND_WORKSPACES.md) remains OPEN / PARTIAL. Worker storage remains a design question. U15 includes manual cleanup of retained individual directories.

**Cross-domain stability (U03):** No configuration change takes effect on an instance during a turn or participation in any active Kanban mission, including waiting. Other instances remain independent. Stop remains available.

**Before G1.3:** write the client-facing functional specification from U01–U15, independent of solution design. Then propose the Git reorganization against the [standards baseline](STANDARDS.md) for user approval. Preserve obsolete material under `/old/` without deletion. This does not replace later strategy-specific design.

At each checkpoint, reconcile decisions and explicit deferrals with the issue and Board, check references and repository state, and verify any authorized publication. A missing answer is not approval.

## G2 — Comparative study

1. **G2.1 — DSH Custom:** assess an independently maintained baseline of DeepSeek Harness. Examine Cordis, plugins, contracts, reuse, removal, dependencies, licenses, build, distribution and maintenance without mandatory upstream synchronization. Do not assume compatibility or savings.
2. **G2.2 — Greenfield:** assess a new core with explicitly selected libraries. Account for construction, integration, testing, dependencies and maintenance. Do not assume better control or lower lifetime cost.
3. **G2.3 — Compare:** use the same user workflows, target quality, resource assumptions and criteria. Map state ownership, responsibilities, optional capabilities and authority flows for both. The earlier 17-domain sketch is a hypothesis, not a prescribed architecture.
4. **G2.4 — Readiness:** document uncertainties and define matched experiments, acceptance criteria and limits before testing. The outcome is a comparison ready for qualification, not a winner.

## G3 — Qualify both options before deciding

Use authorized, representative experiments on **both** strategies. Include Windows-native operation and [external constraints](G1/EXTERNAL_CONSTRAINTS.md). Compare equivalent initial work and subsequent changes, including corrective maintenance and regression checks. Record human supervision, familiarization, review, intervention and correction time separately from agent execution, elapsed time, inference and hardware costs. Compare quality, reliability, autonomy from upstream, and remaining risks. Separate measurements from forecasts; do not present short trials as observed long-term costs.

The user may select A or B, request further evidence, or find neither viable and revisit scope. A strategic choice does not authorize development. Gate numbers after G3 are local to the selected branch. Do not run both production tracks.

## A — DSH Custom: iterate by block

**A/G4 — Cross-cutting scope and gap analysis.** Classify capabilities as keep, adapt, add or remove. Verify retained behavior rather than respecifying it. Establish shared invariants, dependencies, integration boundaries and quality expectations. Evolve independently; change or rewrite core components only for demonstrated needs.


1. **A/G4.1 — Harness Engineering survey:** prepare an extensive, sourced reference independent of DSHermes. Cover tools, context, feedback and execution loops, orchestration, evaluation, reliability, limitations and antipatterns. Compare research, vendor publications, other open-source harnesses and field reports. Separate established practice, emerging approaches, experiments and disputed claims.
2. **A/G4.2 — Reconciliation:** only after the survey, map the evidence to the inventory in light of the retained DSH baseline and proposed changes. Identify support, omissions, contradictions, risks and potential revisions. No automatic changes to accepted needs.
**A/G5 — Repeat for each change block:**

1. Specify the gap, scope and acceptance criteria.
2. Iterate technical design ↔ ergonomics where relevant. Check dependencies and validate the design against shared constraints.
3. Obtain explicit user authorization for this block before implementation.
4. Implement, independently verify and run regression checks. Correct and recheck failures. Obtain acceptance and integrate.
5. Reassess priorities and dependencies before selecting the next block. Authorization does not carry forward.

## B — Greenfield: iterate by release

- **B/G4 — Functional specification:** bound the first useful version, then specify its workflows, interactions, limits and acceptance criteria. Do not specify the entire future product up front.
  1. **B/G4.1 — Harness Engineering survey:** prepare an extensive, sourced reference independent of DSHermes. Cover tools, context, feedback and execution loops, orchestration, evaluation, reliability, limitations and antipatterns. Compare research, vendor publications, other open-source harnesses and field reports. Separate established practice, emerging approaches, experiments and disputed claims.
  2. **B/G4.2 — Reconciliation:** only after the survey, map the evidence to the inventory in light of the greenfield design and first release. Identify support, omissions, contradictions, risks and potential revisions. No automatic changes to accepted needs.
- **B/G5 ↔ B/G6 — Architecture and user experience:** design foundations, contracts, data ownership and security alongside user journeys and prototypes. Either discipline may reopen a decision in the other. Validate both outputs, not a one-way handoff.
- **B/G7 — Realization and validation plan:** define increments, dependencies, task boundaries, integration, independent checks, regression, distribution and maintenance.
- **B/G8 — Explicit authorization:** submit scope, applicable design, prerequisites, risks and stop conditions for user approval. Only then implement, independently verify, obtain acceptance and integrate. Revisit scope and applicable design for the next version; obtain fresh authorization.

## Evidence and reconciliation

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

The user approved G0. The revised roadmap preserves this verdict. Production requires explicit authorization at A/G5 for a block or B/G8 for a version.

- **Initial scope:** Personal use first, with no mandatory migration from Hermes or Codex. A basic chat requires no project, manual workspace setup, Kanban or model-invoked tools. After a normal shutdown, the user must be able to continue an investigation in the same conversation without restating the objective, findings, or useful references. Crash recovery and automatic cross-chat context transfer are not required for this increment.
- **Model access:** The first increment must support a remote OpenAI offering with included quota and local inference via Strata, independently in separate conversations. Cross-provider delegation is a product goal, not a condition for this increment.
- **Product direction:** Profiles share a functional baseline and may differ in instructions, skills, and permissions. Structured project work is optional. Simple delegation and investigation continuity are reference workflows; a profile does not make an ordinary chat a project. U06 now defines memory policy; U07 distinguishes capabilities, profile selection and effective permissions. U08 records permission needs, not proof of enforcement.
- **Economic risk:** Before substantial investment, establish that a third-party harness can use the intended remote quota offering through a provider-supported access method without separate per-token billing. OAuth is preferred, not required; another method is valid if it reaches the same offering and billing arrangement. If documentation is inconclusive, prioritize a targeted G3 check before committing to the integration.
- **G2 architecture risk:** Keep the first increment simple without blocking later integration of profiles, tools, and orchestration. Compare what each candidate would need to change to add those capabilities. Assess the need for core changes and avoid speculative abstractions. Assess the human cost of maintenance and validation and the risk of provider lock-in.
