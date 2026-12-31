# U01 — Conversations

**Functional inventory closed.** This describes the target product, not release order. Low priority means useful but infrequent. Deferred decisions remain open in their owning domains. See the [roadmap](../ROADMAP.md), [workspace study](PROFILES_AND_WORKSPACES.md) and [runtime lifecycle](EXTERNAL_CONSTRAINTS.md).

## U01.1 — Creation and organization

- Start a chat immediately with the customizable default profile, without creating a project or configuring a workspace. Multiple independent chats may share a project and use different profiles. The same profile can answer a casual question or handle structured work.
- Attach, detach or move a chat. Only the base workspace and project instructions change. Preserve history, identity, model, profile and permission mode. Workspace-only write access follows the active workspace, never the union of past ones. No automatic file transfer. A detached chat returns to its own directory, not a shared directory.
- Use projects and multiple tags for classification. Tags do not change permissions. Pinning, extra folders and temporary chats were not selected.
- Allow concurrent turns in separate chats when feasible; visibly queue work when capacity is unavailable.

## U01.2 — Composer

| Interaction | Expected behavior |
| --- | --- |
| Keyboard | Enter sends, Shift+Enter adds a line by default. Allow configuration. |
| Large paste | When pasted text exceeds the visible composer height, offer an attachment or an editable, collapsible block that preserves the text. |
| Attachments | Accept clipboard paste, drag and drop, and file selection. Allow removal before sending. Preview agent-delivered attachments in chat; outgoing previews are not required. |
| Incompatible input | Block submission until removal or a compatible model is selected. Distinguish unsupported input from unsupported format when known. Never silently change models or invoke auxiliary vision. |
| Drafts | Keep text and attachments per chat across navigation and window closure while the runtime remains active. Persistence after quitting is not required. |
| References | Use relative paths for workspace files. `@` references workers only; a mention does not dispatch a mission. Quote the selected passage rather than the whole message. |
| URLs | Keep plain text unless the user explicitly requests retrieval. |
| Controls | Provide provider, model, supported reasoning level, chat profile and permission mode selectors. Profile selection does not guarantee hot switching. Configure tools per profile, not per chat. |
| Shortcuts | Keep context inspection, compaction and reset accessible. Offer slash commands with suggestions. Confirm context reset. |
| Writing aids | Spelling suggestions without automatic replacement are low priority. Dictation and a reusable prompt library were not selected. |

**Input recall is not a draft or an execution queue.** From an empty composer, Up/Down navigates the last three submissions in this chat while the runtime is active, including messages removed from the queue by Stop. Recall text only, not attachments. Preserve command and mention semantics; revalidate on submission. A deleted worker must not be silently replaced by a namesake. Recall never sends or executes anything.

## U01.3 — Active turns

- During a turn, normal submission queues a subsequent message in the same chat. Allow editing or removing pending messages. A distinct steering action delivers a correction as soon as possible before the next action and displays its pending status. It cannot undo completed effects.

| Event | Effect on this chat |
| --- | --- |
| Normal completion | Send the next queued message in order. |
| User presses Stop | Interrupt the turn and discard the pending queue without confirmation. Never dispatch the next message as a side effect of Stop. Keep the partial response marked interrupted. Input recall remains available. |
| Inference cannot continue | Preserve and suspend the queue. Offer retry, proceed to the next message, or clear. Provider recovery alone does not resume work. No silent provider or model switch. |
| Recoverable tool error or permission denial | Not by itself a reason to suspend the queue. The agent can adapt or ask the user. |

Blocking examples include exhausted quota, lost connectivity, an unresponsive local engine, failed credential renewal, an unavailable model and persistent rate limits or server errors. See [U04](PROVIDERS.md) for retry limits, inactivity signals and model switching with a suspended queue. A switch never resumes the queue by itself; a reset discards it. Preserving a paused queue after manual Stop is an alternative for future reconsideration, not the chosen behavior.

## Reset boundary (U03)

[Profile and reset rules](PROFILES.md) preserve visible history but prevent automatic reuse of prior context. Manual reset discards the queue, not input recall. Changing profiles requires an empty queue and triggers a reset. Both actions are blocked during a turn or active Kanban participation. Rewind is limited to questions after the latest reset. Explicit retrieval is not rewind. [U05](INSTRUCTIONS.md) excludes technical injection records from conversation retrieval. Reset invalidates behavioral exceptions and one-off approvals, not the chat permission mode.

## U01.4 — Rewind, branch and duplicate

Apply the [U07 lifecycle rules](TOOLS_AND_SKILLS.md#lifecycle-reconciliation) alongside these history rules, including Stop, reset, archive and deletion. Rewind retains only valid earlier working state; branching never transfers live execution or one-off approvals.

**Rewind** retains the selected user question, removes later messages from history and active context, then reruns that question in the same conversation against the current workspace. No saved state snapshots, file rollback, response variants or automatic branch. Previous external effects remain; a rerun does not grant permission to repeat them.

Two separate low-priority actions preserve the original: branch from a selected point or duplicate the full conversation. Neither action replays past operations.

## U01.5 — History, search and navigation

- Default to an excerpt of the first user message without inference. Never overwrite a manual title.
- Search titles in the sidebar. Filter by project, no project and tags. Cross-chat full-text search is excluded, so grouping matches across chats is not applicable.
- Ctrl+F highlights matches and moves forward or backward through all retained user and assistant messages in the current chat, including unloaded messages and those outside model context. Exclude tool output, terminal logs, attachment contents and image analysis.
- Side markers corresponding to user messages jump directly to those exchanges.

## U01.6 — Archive, delete and restore

Archive manually, find archived chats via a filter and restore them. Only archive supports multiple selection. Block archive and deletion while the turn or queue is active. Deletion is permanent; there is no trash.

1. **Delete chat:** delete history and individual notes but retain workspace files. **Delete everything:** open the second dialog without deleting anything. **Cancel:** leave everything unchanged.
2. **Open workspace:** inspect the individual chat directory without deleting anything. **Confirm deletion:** permanently delete history, individual notes and the individual chat directory. **Cancel:** leave everything intact.

Never delete profile notes or project workspaces through either dialog. Retained individual directories are eligible for [manual cleanup with preview](INVENTORY_U11_U15.md). [U09](DELEGATION.md) also blocks archive, deletion and moves during outstanding delegated work.

## Follow-up and coverage checks

- [U02](PROJECTS.md) covers active-chat move restrictions, unavailable folders, additional grants and restoration after project removal. U08: permission enforcement. U09: independently running missions. U14: paste threshold and slash shortcut review.
- At G1 coverage review, exercise the same queue twice: submit A, queue B and C, then Stop. Neither B nor C runs; Up recalls C then B. Repeat with a blocking outage instead: B and C remain queued even after reconnection.
- Move a chat from X through its individual workspace to Y. Confirm history is intact and write scope follows the active location. Inspect the individual directory from the deletion dialog and cancel; neither project nor chat data should change.

See [U06](CONTEXT_AND_MEMORY.md) for request inspection, restart, handoff and note ownership across resets, duplication and archival.
