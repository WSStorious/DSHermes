# DSHermes — Glossary

Use this guide to resolve ambiguous terms. Linked domain decisions take precedence. Add distinctions at checkpoints when confusion could change behavior.

## Requirements and evidence

- **Direct link:** a capability addresses part or all of an explicit client item. **Refinement:** a supporting rule or exception derived from inventory decisions. Neither proves satisfaction.
- **Register approval:** acceptance of the requirements baseline, not validation of the UML model, product verification or authorization to implement.
- **Suspension vs abandonment:** a suspended Kanban mission retains the pilot conversation protections of FR-U09-005. Abandonment ends that mission; stopping one card is not abandonment.

## Authority — [U05](../../old/baseline-e058b9c/Docs/G1/INSTRUCTIONS.md) and [U03](../../old/baseline-e058b9c/Docs/G1/PROFILES.md)

| Term | Meaning |
| --- | --- |
| Effective permission | What the runtime actually allows, independently of model instructions. |
| Permission mode | Persistent policy governing access and approvals in a chat. A context reset does not change it. |
| Chat grant | Additional access or action approval for this conversation. Survives reset and restart, unlike a one-off approval. See [U08](../../old/baseline-e058b9c/Docs/G1/PERMISSIONS.md). |
| Subagent vs delegated profile | A subagent uses the main agent’s permissions; a separate target profile uses its own. |
| One-off authorization | User approval for a specific operation, not a standing grant. |
| Behavioral exception | Explicit user departure from a lower-priority instruction for a particular request. It cannot confer runtime rights. |
| Effective instructions | Instructions actually sent by DSHermes, not necessarily the latest saved text or a guarantee of model compliance. |

## Continuity — [U01](../../old/baseline-e058b9c/Docs/G1/CONVERSATIONS.md) and [U05](../../old/baseline-e058b9c/Docs/G1/INSTRUCTIONS.md)

| Term | Meaning |
| --- | --- |
| Conversation history | Retained exchanges visible to the user. Not everything visible is eligible for model retrieval. |
| Inference context | Information supplied to the model for a particular request. |
| Reset | Boundary that discards prior inference context and reloads current instructions without deleting conversational history. |
| Compaction | Reducing the context needed to continue work. Not a reset or a new source of authority. |

## Capabilities — [U07](../../old/baseline-e058b9c/Docs/G1/TOOLS_AND_SKILLS.md)

- **Capability:** an expected outcome, not necessarily a dedicated tool.
- **Tool:** an operation exposed to the agent. Profile selection, current availability and effective permission are distinct.
- **Skill:** reusable procedural guidance and optional resources, not authority to execute. A fork evolves independently.
- **Temporary execution state:** reusable working data, distinct from chat history, memory and durable exports.
- **TODO:** interactive progress list. Reordering and removal are user requests, not free-text editing.
- **Plan:** collaborative strategy subject to review, not a permission mode.
- **Goal:** explicitly requested persistent objective. When combined with a Plan it is the final step, not a competing loop.

## Execution — [U02](../../old/baseline-e058b9c/Docs/G1/PROJECTS.md), [U03](../../old/baseline-e058b9c/Docs/G1/PROFILES.md) and [U04](../../old/baseline-e058b9c/Docs/G1/PROVIDERS.md)

| Term | Meaning |
| --- | --- |
| Profile | Reusable configuration for either Chat or Worker use, not a running agent. |
| Instance | Individual execution using a profile. Its configuration can be frozen independently of other uses of the same profile. |
| Direct specialist mission | One assignment outside Kanban. The pilot can follow up after the report. |
| Kanban mission | One objective organized into cards with dependencies and validation. A target does not establish project membership or permissions. |
| Automation | A centrally managed task or model-free command with an optional working directory, not a project association. |
| Model-free script | A command executed under OS account rights without an agent permission mode. |
| Conversation export | A readable user-selected record, not inference context transfer, diagnostic export or a restorable backup. |
| Connection | Configured route to an inference source. Its identity is distinct from a display name or an engine-reported provider ID. |
| Model selection | Model identifier resolved within its source and connection, not a bare display name or an account. |
| Context | Material available to the model for one request, distinct from recorded history and cumulative usage. |
| Compaction | Reducing active context while retaining history, without changing authority. |
| Individual memory | Optional notes belonging to a chat, not its current pilot. |
| Persistent memory | Optional notes belonging to an interactive profile across chats, used instead of individual memory. |
