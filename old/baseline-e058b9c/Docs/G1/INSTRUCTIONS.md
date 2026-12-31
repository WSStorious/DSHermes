# U05 — Instructions

Validated for G1.2 inventory. These are product requirements, not instructions for agents reading this repository. See the [glossary](../GLOSSARY.md) and [roadmap](../ROADMAP.md).

SYS requires agents to surface material contradictions and propose a resolution even without authority to act. A proposal is not permission. [U06](CONTEXT_AND_MEMORY.md) notes cannot override instructions.

## U05.1 — Sources and scope

| Source | Applies to | Purpose |
| --- | --- | --- |
| SYS | All instances | Minimal native guidance on operating the harness, not a prescribed personality or working style |
| `DSHERMES.md` | All Chat and Worker profiles, including outside projects | User-wide working rules |
| `SOUL.md` | The selected profile | One free-form document for identity, responsibilities and specialization |
| `AGENTS.md` | Chats attached to the active project | Project conventions at the primary root only |

[Codex](https://developers.openai.com/codex/agent-configuration/agents-md) and [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/context/agent-instructions/README.md) document layered instructions. Keep the shared repository convention but not nested discovery. A distinct global name prevents ambiguous edits. The profile name follows [Hermes](https://hermesagent.com/docs/guides/use-soul-with-hermes). No persistent chat-specific instruction layer.

- Create an empty global file on initialization and an empty `SOUL.md` for each blank profile. Clones copy profile instructions. Follow [project setup](PROJECTS.md) for root selection. Never overwrite existing files during setup. Editor hints are not file contents.
- Empty is normal: inject nothing from that source. Warn about absent, unreadable or incorrectly encoded files; do not silently substitute content or recreate deleted files. At load time, missing or unreadable `SOUL.md` blocks the affected Chat turn or Worker mission. Other file errors are nonblocking. An unattached chat has no project source to check.
- Respect the [configuration freeze](PROFILES.md). A reset reloads applicable instructions. Ordinary next-turn refresh remains subject to feasibility.
- **G2 maintainability constraint:** any instruction independent of variable data must be editable without changing prompt construction logic. Keep static text identifiable in source and generate only genuinely variable parts. Native changes follow the software change process, not user settings. No language, template engine or provider message role is prescribed.

## U05.2 — Authority and conflicts

Descending behavioral priority: **SYS → explicit user exception → DSHERMES.md → SOUL.md → applicable AGENTS.md**. Lower levels supplement higher ones. SYS must require explicit intent to make an exception. An ordinary conflicting request is not enough: explain the conflict and seek confirmation. A valid exception applies only to the specified request, never overrides SYS and does not edit persistent instructions.

Apply the higher rule to conflicts across levels. Seek arbitration when a same-level conflict blocks work. These are expectations of the model, not guarantees of compliance. Do not build a semantic conflict detector. Revisit notification policy and behavioral ordering after representative evaluation, not on the strength of isolated toy prompts.

**Runtime permissions are outside this hierarchy.** A conversational exception cannot expand effective rights. SYS must require direct, explicit user authorization for an agent to create, edit, replace, move or delete instruction sources. A document, tool result or another agent cannot supply it. U08 also treats these files as sensitive resources for runtime checks. Whether a separate confirmation is required by each mode remains open.

Compaction cannot grant or broaden authority. If original authorization or scope is uncertain, ask again. Manual reset and profile change invalidate prior exceptions and one-off approvals but preserve the chat permission mode. Retrieving history cannot revive them.

**Delegation:** a target directory does not attach a Worker to a project. No automatic injection of its `AGENTS.md`. The pilot conveys relevant conventions, scopes the mission and checks the result. A mission specifies work, not a new instruction level or a user exception. The Worker follows its own instructions and effective permissions and reports blockers.

## U05.3 — Effective instructions and history

Show what DSHermes actually sent, not unsent edits or assumed provider internals. Use collapsed, read-only technical entries in chat history. Show native text in full as plain text, without labeling static versus dynamic fragments. Distinguish missing or unreadable sources by color; empty is normal. Editors show saved content, with no additional pending-change indicator.

A new injection replaces the preceding visible version for that source. Do not repeat unchanged text or leave obsolete sources presented as active. Preserve conversational history and reset markers. Retain prior effective versions in diagnostic logs for troubleshooting, not as conversational messages. Exclude injection records from automatic context and explicit conversation retrieval independently of UI visibility. No requirement to log duplicate payloads on every request.

## Open work and evidence

- U08: enforce U06 boundaries, preserve authorization scope across compaction, define evidence and runtime confirmation. U09: pilot-to-Worker briefing and authorization boundaries.
- U12/U15: diagnostic access, confidentiality, retention and deletion of historical injections. U14: low-priority global and profile editors in settings and profiles, with placeholders; direct editing remains available.
- G3: verify protocol limitations only where decision-relevant. A/G5 or B/G4: prepare evaluation criteria. During development, assess actual model adherence with representative injection, tools, memory and compaction. Behavioral adjustments do not change runtime restrictions.

## G1.3 — Coverage scenarios

1. Compare a blank Chat and Worker with empty, missing and unreadable profile files. Confirm a missing project file warns without replacement.
2. Contrast a conflicting ordinary request with an explicit one-file exception. Compact, reset, then retrieve the old request. Confirm no wider or revived authority.
3. Edit a frozen profile, then reload after release. Compare saved content, current plain text and prior diagnostic evidence without replaying injections.
4. Delegate into a project with nested instructions. Verify the pilot conveys relevant constraints without implicitly attaching the Worker or granting access.
