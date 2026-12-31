# U08 — Permissions

**G1.2 · Validated for functional inventory.** This records capabilities and existing decisions, not a complete policy, a security guarantee, a delivery commitment or permission to develop.

## U08.1–2 — Modes and reach

The profile supplies the initial mode; the chat owns the current selection. Tool availability, access to a resource, permission to act and the user's mandate are different. A skill or Plan cannot expand any runtime right. See [U03](PROFILES.md), [U05](INSTRUCTIONS.md) and [U07](TOOLS_AND_SKILLS.md).

| Mode | Functional intent |
| --- | --- |
| N1 — Workspace Write | Work within the workspace and explicit grants. Request additional access when needed. Sensitive actions may require confirmation even within writable scope. |
| N2 — Auto / Smart | Reduce interruptions by automatically assessing risk. Neither a restricted baseline with exceptions nor Full Access with filtering has been selected. |
| N3 — Full Access | Extended access without ordinary harness approval prompts. Does not override the user's instructions or confer unavailable system rights. |

N1 is the [U02](PROJECTS.md) workspace baseline, not a global read-only mode. Additional folders **extend** access (Read Only by default, or Read Write); they never cap broader rights. A read grant on an additional folder does not restrict N3. An additional folder is not another instruction root. No mode is selected here as the shipped default.

## U08.3–4 — Access requests and sensitive operations

- Offer **Allow once**, **Allow for this chat** and **Deny** for both access and sensitive actions. A file request covers that file; a folder request covers that folder. Only the requested action and scope are granted. Reading does not grant writing. Use additional workspace folders for custom or standing extensions, not a second scope editor in the prompt.
- Show the operation, target, agent justification, identified risk and potential consequences. Make the exact command available for inspection when applicable. Silence, timeout and clarification are not consent.
- A refusal is not a permanent ban. Do not retry through a different tool or repeat the request unchanged. Continue independent work. Revisit only if circumstances change or the user requests it. See U08.7 for the distinct delegation boundary.
- Separate resource reach from sensitive-action control rather than configuring a universal matrix of elementary operations. Reference families: destructive deletion, hard-to-recover overwrites, destructive Git history changes, system configuration, software installation/removal, permission or security changes, destructive database operations, external publication or sensitive data transfer, and interruption of external services or processes. These categories are not a list of mandatory prompts in every mode.

## U08.5–6 — Network, credentials and isolation

Distinguish public consultation, authenticated interaction and outbound disclosure. Public search, documentation and downloads need no systematic confirmation when available and authorized. A search query can itself disclose workspace data. Control outbound transfers regardless of transport.

Manage service-bound credentials (add, edit, remove) and allow manual user authentication. All profiles may use configured credentials through the harness, subject to effective permissions; this does not mean disclosing secrets to models. Protect secrets in conversations, outputs and logs. Authentication and authorization to act on a service are separate. No decision that preconfiguration alone constitutes consent to authenticate in N1. Preserve [U07](TOOLS_AND_SKILLS.md) dedicated browser boundaries.

Identify active isolation and distinguish requested from effective restrictions. Report limits and never silently substitute an unisolated environment. This is not a claim that every external tool, command or script can be confined.

## U08.7 — Delegation

- **Subagent:** same permissions as the main agent.
- **Delegation to another profile:** the target profile's own permissions apply, not a ceiling inherited from the pilot. No additional per-mission permission matrix. An N1 pilot may delegate to an N3 Worker. The pilot must communicate the user's constraints and prohibitions in the brief; a refused access request is not automatically a runtime restriction on every profile. Delegation does not erase the user's mandate.

[U09](DELEGATION.md) covers delegation workflows, target selection and communication, not just Kanban. A profile's permissions do not determine project membership or automatically inject target instructions.

## U08.8 — Grant lifecycle

- Inspect and revoke individual or all additional chat grants. Revocation is prospective: operations already engaged may finish; subsequent operations use current rights. Runtime permission decisions do not require model acknowledgement. This does not lift the general U03 configuration freeze.
- Chat grants persist through chat switches, compaction, context reset, restart and Rewind. Rewind never resurrects revoked rights. Changing profile or workspace invalidates additional chat grants. The chat's mode is separate. A reset still invalidates one-off approvals and behavioral exceptions under U05.
- Branches and duplicates receive independent copies of currently valid chat grants, not previously revoked grants or single-use approvals. No synchronization. A single-use approval is bound to the requested operation.

## Evidence, deferrals and coverage

Source comparison, not runtime tests. [Codex execution policy](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/exec_policy.rs) is the main reference for sensitive actions. [Hermes](https://github.com/NousResearch/hermes-agent/blob/a725997be99b880c339b3386ac502d5e78049922/apps/docs/content/en/user-guide/security.md) documents dangerous-command screening and Smart review. [DeepSeek Harness Auto](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/experimental/auto-review/README.md) reviews calls before Full Access execution. The labels are not interchangeable security guarantees.

- **Post-G3 design (A/G5 or B/G4):** refine confirmation boundaries, authentication consent, pending requests, delegation of specific grants and denial feedback where needed. U13 covers settings; U14 owns presentation.
- **G2/G3:** qualify N2 against evidence, enforcement across file tools, shells and scripts, and isolation failure handling. **No live N1/N2/N3 mode switch is approved**, including N1 ↔ N3. Revisit feasibility against instance stability and actual reviewer behavior.
- **G1.3:** contrast an additional read grant in N1 and N3; request a sensitive write inside scope; revoke a chat grant mid-transfer and branch after revocation; compare reset with a profile change; contrast a subagent with a separate Worker; distinguish signing in from publishing; check unavailable isolation is visible.
