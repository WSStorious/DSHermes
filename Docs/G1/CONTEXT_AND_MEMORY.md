# U06 — Context and memory

G1.2 functional inventory. No architecture, delivery commitment or development authorization. See [evidence and open questions](COMPACTION_EVIDENCE.md). Here **pilot** means the interactive Chat profile even without delegation; **chat** means the conversation.

## U06.1 — What the user can inspect

History records what happened. Context is what the active model receives or can use for a particular request. Memory is a separate, optional notebook. Neither input recall nor reopening a chat means replaying history. Continuity must work with memory disabled.

- Use a compact Codex-style gauge with token details on demand. Distinguish current occupancy from cumulative consumption across requests. Report only confirmed figures; mark unavailable data unknown, never estimate or substitute zero.
- Inspect each request in the latest turn, including intermediate tool steps. Identify instructions, exchanges, summaries, consulted notes, tool material and attachments where available. Content inspection need not duplicate shared material or imply a measured token breakdown. Respect [U05](INSTRUCTIONS.md): superseded injections are diagnostic only. Never infer opaque content.
- Group long runs of tool calls adaptively, with expandable details. Count calls, not distinct tools. No fixed cutoff. U12 covers extended diagnostics and treatment of cached and reasoning data; U14 owns presentation.

## U06.2 — Compaction

Prefer native behavior supported by the actual connection. Preserve provider capabilities rather than standardizing on the least capable route. Avoid competing automatic compactors. When native handling is unavailable or insufficient, any generative harness fallback uses **only the active model and connection**. No auxiliary service, alternate account or local-to-remote substitution. Normal usage and quota apply without a separate budget or confirmation; show additional usage when known.

- Automatic compaction is enabled by default and occurs within an active turn, including Kanban work. It is inherent processing, not a configuration change. Put sensitive controls (including disabling harness automation, thresholds and log verbosity) in collapsed Debug settings with a warning (U13/U14). They cannot promise to disable autonomous server behavior.
- For harness prevention, target a configurable 80% default only where reliable occupancy and capacity are available and the harness is responsible. This is not a detection algorithm. With unknown usage, allow corrective action on confirmed overflow. No automatic compaction specifically on model change. Manual compaction (illustratively `/compact`) remains independent and, like `/clear`, unavailable during a turn or active Kanban participation.
- Keep visible history intact. Preserve effective instructions, configuration and necessary tool definitions separately from summaries. Favor recent verbatim exchanges according to available space, not a fixed message count. Reduce older verbose results and redundant discussion. Retain objectives, decisions, constraints, results, references, rejected hypotheses, blockers and unfinished work. Original exchanges take precedence. Summaries cannot grant or extend authority; ask when uncertain.
- Reject empty or invalid results. Preserve prior context on failure, report the failure and keep the overflow warning until resolved. Never silently truncate or reset. Manual recovery may include switching again.
- On the same source, retain compatible checkpoints; otherwise rebuild from eligible material. A common provider does not guarantee model compatibility. Across sources honor the explicit [U04](PROVIDERS.md) transfer/reset choice. When keeping context, reconstruct as needed from usable history since the last reset, excluding incompatible opaque objects. No parallel summary just in case. Mid-chat source switching is secondary to profile and delegation workflows.
- Keep collapsible compaction events in history, including successive events. Show known origin, trigger (manual, automatic or corrective), model, before/after occupancy, cost, readable summary or failure reason. For confirmed completion without details: `Context compacted · No data`. Never manufacture an event from missing telemetry.

## U06.3 — Resume and handoff

Minimizing or closing a window while the runtime continues is not shutdown. On controlled runtime exit preserve progress and identify interrupted work. On restart show the last exchange without inference or automatic replay. Resume on request, checking only facts that could have changed and affect the decision, within permissions. Crash recovery is separate.

Offer a one-off local Markdown handoff export based on current context, including usable compactions. A non-generative path during saturation or outage is preferred, not guaranteed. Do not start or populate a new conversation. Incremental editing, workspace placement and Git publication are ordinary user-directed workflows, not handoff automation.

Never pull in a memory document for export. A relevant constraint discussed in the chat is eligible even if originally remembered; an unused preference is not. Respect [U03](PROFILES.md) reset boundaries: earlier visible user and assistant exchanges require explicit retrieval, tool results targeted retrieval. No historical thinking or instruction injections.

## U06.4 — One notebook at a time

A note is a reminder, not an instruction layer. No project memory. Default and blank Chat profiles start with memory off. Settings belong to the profile.

| MEMORY | PERSISTENT_MEMORY | Pilot access |
| --- | --- | --- |
| Off | Inactive | None; retain documents |
| On | Off | Individual notes owned by this chat, including after restart |
| On | On | Only this profile's notes across chats and projects; warn on activation |

Switching pilots or toggling persistence selects a resource. It never migrates, synchronizes, merges or deletes notes. With persistence newly enabled and no prior profile notes, start empty, even if the chat has notes. Returning to individual mode exposes that chat's own notes again. Only the user deliberately transfers notes. `/clear` resets context, not notebooks. No automatic injection. Changes become available on the next authorized consultation, in other chats from their next turn; never retroactively change a request.

## U06.5 — Access, approval and maintenance

The pilot may consult the selected document on initiative. Agent-initiated entries are limited to user information and explicitly expressed preferences, in the spirit of USER.md. Never turn a task-specific technique into a user convention or collect arbitrary project facts. Users may request other content or edit freely. Exact quotation is not required unless requested. No note changes permissions or instruction priority.

| Agent action | Individual | Persistent |
| --- | --- | --- |
| Add within scope | May add autonomously with trace | Present the exact proposed entry and obtain prior approval |
| Correct, remove or reorganize | Show proposed change and obtain approval | Same |

When a current explicit fact contradicts a note, use the current fact, flag the conflict and propose correction or deletion. Do not silently fix it. No expiry, scheduled cleanup or supervising agent. Show character usage per document and reject agent writes exceeding the cap (value open). Do not constrain direct user edits by that cap. At capacity, propose specific reductions or regrouping for review, never automatic merging or compression.

Record who did what, when and in which scope. Compact clickable events such as `PILOT consulted chat memory` link to management without printing notes. Settings → Memory lists Profiles, then Active chats by display name, with a separate Disabled section retaining user access. Each item offers Open folder and an expandable plain-text editor. Confirm clearing all notes.

Archived chats are excluded even when disabled. No product edits through UI, API or agents before unarchiving. External file edits are outside product control; use current contents on restoration, without monitoring.

## U06.6 — Isolation and lifecycle

- Workers have context and compaction but **no memory**, controls or manager entries. Neither read-only access nor a disabled Worker selector is required. The pilot briefs the Worker. A note never changes a dispatched mission. If relevant, the pilot comments on the active task. U09 must define when comments reach ongoing work, using Hermes Kanban as a functional reference, not assuming delivery semantics.
- Freeze memory configuration during turns and active Kanban participation, including waiting. Ordinary permitted consultations and note edits remain possible.
- Clone only applicable settings, never notes. Full chat duplication makes an independent copy of individual notes. For low-priority branches use notes at the split if available, otherwise start empty. Do not create versioning solely for this.
- Chat deletion concerns its individual notes; profile deletion concerns its persistent notes, never the other owner's data. U15 covers cleanup and confirmation details. Concurrent writers must not silently lose changes.

## G1.5 — Scenarios to retain

- Compare parallel topics, disabled memory, reset, pilot changes and persistence round trips. Check isolation, explicit history retrieval and independent copies.
- Exercise repeated compactions, failure at capacity, smaller windows within and across providers, restart without replay and handoff without unused notes.
- Verify waiting pilots, Worker isolation, task comments and concurrent edits. Check disabled and archived documents separately.
- Drift case: a batch move used SHA-256 checks and a general integrity rule appeared in notes. The origin of the behavior is unproven. Check whether a pilot falsely attributes a technique to the user, repeats it on unrelated large transfers or persists it without approval. Observe limited individual autonomy rather than hiding drift by disabling all writes. Qualify against representative runtime behavior later.
