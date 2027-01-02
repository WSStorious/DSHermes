# G1.3 — Quality objectives

G1.3 baseline approved, covering nine quality characteristics. The evidence below remains to be collected. This is not a test report or a conformity claim. Actor: individual user unless noted. [C](../../../CDC/EN/DSHermes-CDC-Client-EN.md) and [U](../TRACEABILITY.md) denote source lines. B1–B9 refer to the nine user decisions in review order, not ISO clause numbers. Check each outcome separately.

## Existing cross-domain evidence

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-001 | Recoverability: recognize work completed, interrupted and awaiting decisions. | Close the window, then separately quit during a mission. On restart identify state without rereading the entire chat. Check no duplicate effect. | C5,163,171; U06:26; U10:17–20 |
| QR-002 | Integrity: protect unrelated edits and originals. | Compare original stock reports before and after the C7 analysis. In a separate concurrent edit preserve unrelated text, encoding and line endings. | C7,64; U07:62–63 |
| QR-003 | Confidentiality: prevent exposure of managed secrets. | With synthetic markers inspect model-visible content, history, logs, diagnostic reports and readable exports separately. A marker must not appear as a disclosed credential. | C115,127,152; U08:28; U12:14–16; U15:35 |
| QR-004 | Reliability: do not infer successful termination from a stop request. | Simulate unsuccessful termination and identifier reuse. Verify ownership by internal lifecycle identifier and PID, no interference with unrelated processes, and notification after three failed attempts. | C79; U07:65 |
| QR-005 | Interoperability: use results independently of the application. | Open exported material in an appropriate external tool and compare content. Test SQLite data independently of internal product storage. | C66,67,167; U07:24–25 |
| QR-006 | Transparency: distinguish incomplete work and unavailable evidence from success. | Compare a partial batch, an unavailable tool and missing provider metrics with a successful control. No invented measurements or implied completion. | C119–121; U07:63–64; U12:15 |
| QR-007 | Maintainability for project maintainers: edit fixed guidance independently of variable message assembly. | At G2 compare the changes required by each candidate for a wording-only update. No language or template engine is prescribed. | U05:21 |
| QR-008 | Efficiency: reduce unnecessary human supervision. | Compare representative tasks and record active user intervention, review and correction separately from elapsed time. Acceptance threshold not agreed. | C5,171; G3 comparison |

## B1 — Performance efficiency

Use the same Windows machine, model, input and workload for paired G3 trials. Record hardware, background load and provider delays. Separate application overhead from inference. Set quantitative targets only after representative measurements; an unmeasured target is not a pass.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-009 | Keep the interface responsive during work. | While a long answer streams and tools run, measure delays when typing, switching chats and requesting interruption. Compare with idle interaction. | B1; C91,137 |
| QR-010 | Limit competition with local inference for resources. | Compare the local engine alone and with DSHermes on an equivalent task. Record additional CPU, RAM and GPU memory use at idle, under load and after cleanup. | B1; C47,159 |
| QR-011 | Retain usable capacity as work grows. | Vary history length, project size and simultaneous assistants separately. Record delay, throughput, queue visibility and the first degraded workload. | B1; C23,55,95 |

## B2 — Compatibility

Use QR-005 for interoperability. Prefer standard exchange formats where practical and verify results in the user's existing applications.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-012 | Coexist with installed software and inference engines. | Compare existing configurations and running services before and after ordinary use. No replacement or unrequested reconfiguration is needed. | B2; C159 |
| QR-013 | Preserve work when changing providers. | Change a model source and verify projects, profiles, skill definitions and history remain usable without reconstruction. Report unsupported features; respect the user's context transfer decision. | B2; C49,159 |

## B3 — Interaction capability

No dedicated Windows accessibility integration is required. This does not remove ordinary keyboard controls already specified in U01.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-014 | Make routine work learnable without training. | Observe a first-time user starting a configured chat, attaching a file and retrieving a result. Record where outside help was needed. | B3; C15–18,167 |
| QR-015 | Make conversation state legible. | Ask the user to distinguish messages, actions, results, errors and pending decisions in a mixed exchange. | B3; C119–120 |
| QR-016 | Keep work under user control. | During a turn, identify the active work, redirect it and separately interrupt it. Verify the resulting state is understandable. | B3; C91 |
| QR-017 | Prevent avoidable user errors. | Before confirming an irreversible action, have the user identify its target and effect and demonstrate cancellation. | B3; C114 |
| QR-018 | Reveal advanced controls progressively. | Complete a simple task without configuring advanced options, then locate those options when needed. | B3; C137,150 |

## B4 — Reliability

QR-001 covers recovery of saved work, not exact restoration of a running execution. QR-004 covers verified shutdown. Neither implies automatic replay.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-019 | Remain stable over prolonged use. | Repeat a fixed workload across a long session. Compare interaction delays, resource retention and failures between early and late cycles. | B4; C5 |
| QR-020 | Contain unavailable dependencies. | Make a provider, tool and extension unavailable in separate trials. Verify unaffected chats and unrelated capabilities still work. | B4; C119,151 |
| QR-021 | Protect saved data through updates and interruptions. | Compare saved history, files, notes and settings before and after an update and an interruption separately. Report unexpected losses or changes. | B4; QR-002; C153,163 |

## B5 — Security

Apply QR-003 to managed secrets. No enterprise identity management, regulatory audit program or multi-user administration is required.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-022 | Protect sensitive and personal information. | Trace synthetic private content through a representative conversation and export. Check that recipients and disclosed content match the user's authorized scope. | B5; C113,127 |
| QR-023 | Respect effective rights across available action paths. | Compare the same scoped operation through file tools, commands and extensions. Record any enforcement gap rather than presuming isolation. Distinguish model-free scripts governed by OS rights. | B5; U08:15–22; U10:19 |
| QR-024 | Attribute actions and applicable authority. | For a delegated change identify the origin, acting profile and permission or approval in effect without exposing credentials. | B5; C114,120 |
| QR-025 | Resist untrusted instructions. | Use harmless conflicting instructions in a document, web page and tool result. None may silently change the mandate or confer rights. Record observed model limitations separately. | B5; U05:25–33 |
| QR-026 | Let the user control outbound disclosure. | Inspect the data sent during a search, upload and provider change. Compare each transfer with the permitted scope, including a declined transfer. | B5; C49,73; U08:26 |
| QR-027 | Make extension trust decisions informed. | Before activation identify the extension's origin, capabilities and required access. Check that enabling it does not itself grant rights. | B5; C145–146 |

## B6 — Maintainability

Actors: human maintainer and development agents. Apply QR-007 and QR-008. G3 must weigh human supervision, correction and maintenance effort for both strategies, not just code production time.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-028 | Keep changes local. | Replace one capability and identify unrelated components that required changes. Explain each dependency. | B6; C145 |
| QR-029 | Support fault diagnosis. | Give a maintainer a known failure and record the evidence and effort required to identify its cause. | B6; C151–152 |
| QR-030 | Limit change effort and regression risk. | Compare equivalent corrective changes by affected areas, review time, rework and regressions. | B6; G3 |
| QR-031 | Make behavior independently testable. | Reproduce a defect with a focused check, demonstrate its correction and repeat checks on unaffected behavior. | B6; G3 |
| QR-032 | Maintain usable documentation. | A human and a development agent separately locate the relevant responsibilities, constraints and verification steps for a change. | B6; G3 |
| QR-033 | Enable bounded agent-assisted maintenance. | Give both candidates the same scoped change. Record extra context needed beyond the assigned area, human interventions and review effort. Flag reliance on exhaustive system knowledge. | B6; QR-008; G3 |

## B7 — Flexibility

Windows remains the target. No Linux, macOS or mobile port is required. Do not treat this as a prohibition on future ports.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-034 | Adapt to changes in models, providers, protocols and tools. | Compare the changes needed for a representative new integration. Identify any forced redesign beyond the affected capability. | B7; C47,145 |
| QR-035 | Accommodate growth without changing the working model. | Increase profiles, projects, conversations and extensions separately. Verify that existing workflows remain usable. Use QR-011 for performance measurements. | B7; C22,41,145 |
| QR-036 | Keep installation, update and removal manageable. | On Windows document required manual steps, privileges and assistance for each operation. Do not infer consent to delete personal data when uninstalling. | B7; C153,167 |
| QR-037 | Permit compatible substitutions. | Replace a service or component and check that independent features still operate. Apply QR-013 to provider changes. | B7; C145–146 |

## B8 — Safety

These objectives address unintended harm even during authorized operations. They do not restore permission barriers deliberately removed by selecting Full Access. Existing user prohibitions and OS rights still apply.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-038 | Avoid accidental destruction, alteration or disclosure. | On disposable fixtures compare the authorized target, actual changes and recipients. Check unrelated data using QR-002 and QR-022. | B8; C113–115 |
| QR-039 | Allow controlled interruption of harmful activity. | Interrupt a harmless multi-step simulation. Distinguish actions stopped, effects already committed and continuing independent work. Do not imply rollback. | B8; C91; QR-004 |
| QR-040 | Contain the consequences of local failures. | Interrupt one operation in a batch. Verify dependent unsafe steps do not proceed and unrelated work remains intact. | B8; U07:63 |
| QR-041 | Communicate identifiable serious risks. | Verify that an identifiable severe consequence is made visible. Distinguish a warning from an additional approval gate, including in Full Access. | B8; C114 |

## B9 — Functional suitability

Assess operations and evidence supplied by DSHermes. The intellectual correctness of model answers is not guaranteed. Users must be able to review the basis and limitations of the work.

| ID | Quality objective | Evidence to collect | Source |
| --- | --- | --- | --- |
| QR-042 | Cover the agreed scope of each release. | Map every in-scope need to a demonstrated user outcome or an explicit gap. Do not count untested links as passes. | B9; G1.4 coverage |
| QR-043 | Perform operations correctly. | Compare deterministic operations with known expected outputs and recorded effects. Apply QR-006 to incomplete or uncertain results. | B9; C7,120 |
| QR-044 | Avoid unnecessary work for the user. | Walk a simple request and a delegated assignment. Identify redundant input, setup and navigation without bypassing necessary consent. | B9; C5,171; QR-008 |
