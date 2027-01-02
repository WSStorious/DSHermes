# G1.3 · U01 — Conversations

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each row completes “The user shall be able to…”. For automatic outcomes, the application must enforce the stated result. Verification: demonstration with observable history, files and activity records. Record each listed check or variant independently; a partial pass never satisfies a row.

Sources at `98de854`: **C** = line in the [English client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md); **I** = line in the [U01 decision record](../../../old/baseline-e058b9c/Docs/G1/CONVERSATIONS.md). A dash denotes an inventory-only refinement, not a missing citation. IDs remain stable across revisions. No implementation or release order is prescribed.

## Starting and organizing conversations

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-001 | Start a standalone conversation | Send a first message with Default, no project and no manual workspace setup. | 15 | 7 |
| FR-U01-002 | Start a conversation in an existing project | The new conversation appears under the selected project. | 15 | 7–8 |
| FR-U01-003 | Use separate assistants in the same project | Selecting profile B in a second chat leaves profile A selected in the first. | 23 | 7 |
| FR-U01-004 | Run independent turns when capacity permits | With two available slots, both chats progress before either finishes. | 23 | 10 |
| FR-U01-005 | Expose a capacity wait | When capacity is exhausted, the waiting turn is visibly queued. | 23 | 10 |
| FR-U01-006 | Change project membership | For attach, move and detach, score separately: (a) conversation identity, (b) history, (c) model, (d) profile and (e) mode remain unchanged. | 24 | 8 |
| FR-U01-007 | Keep files in place during moves | No original file moves or is copied automatically. Detaching returns to the chat’s individual directory. | 24 | 8 |
| FR-U01-008 | Apply destination scope | Verify the new project instructions apply and prior workspace-only write access is not retained. Check these outcomes separately. | 24 | 8 |
| FR-U01-009 | Classify a chat with several tags | Both tags remain assigned. Adding or removing one never changes access rights. | 29 | 9 |

## Preparing a message

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-010 | Configure submission keys | Check Enter sends and Shift+Enter inserts a newline by default. Change the mapping and verify the configured behavior. | — | 16 |
| FR-U01-011 | Handle a paste taller than the visible input | Check attachment and editable collapsible block options separately. Recover the complete pasted text from each. | 16 | 17 |
| FR-U01-012 | Add attachments | Try clipboard, drag and drop and file picker separately with supported documents and images. | 16 | 18 |
| FR-U01-013 | Remove an attachment before sending | The removed item is not submitted. | 16 | 18 |
| FR-U01-014 | Inspect delivered material | Preview a delivered attachment in chat and retrieve the original file. Verify each separately. | 18 | 18 |
| FR-U01-015 | Prevent incompatible submissions | An unsupported input blocks sending until removed or a suitable model is chosen. No automatic model change or auxiliary vision request occurs. | 16 | 19 |
| FR-U01-016 | Explain incompatibility | Where known, distinguish unsupported input type from unsupported file format. | 16 | 19 |
| FR-U01-017 | Retain separate drafts | Switch chats and reopen the window while the runtime remains active. Check unsent text and attachments independently in each chat. | 30 | 20 |
| FR-U01-018 | Identify workspace files | The file reference uses a path relative to the workspace. | 16 | 21 |
| FR-U01-019 | Quote selected text | Only the selected passage is quoted, not the full message. | 16 | 21 |
| FR-U01-020 | Mention a Worker without dispatching it | A Worker mention identifies the intended Worker but creates no assignment. Other profile types are not Worker targets. | — | 21 |
| FR-U01-021 | Keep pasted URLs inert | Pasting a URL alone causes no retrieval. | — | 22 |
| FR-U01-022 | Access chat settings from the composer | Check provider, model, supported reasoning effort, Chat profile and permitted mode selection separately. Tool configuration remains profile-based. | 137,48 | 23 |
| FR-U01-023 | Access context controls | Check inspection, compaction and reset separately. Cancelling reset at confirmation preserves the prior context. | 55,56 | 24 |
| FR-U01-024 | Discover slash commands | Typing the command prefix displays suggestions. | — | 24 |
| FR-U01-025 | Offer spelling suggestions (low priority) | A suggested correction does not replace the input automatically. | — | 25 |

## Recalling input

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-026 | Recall recent submissions | From empty input navigate backward and forward through the last three submissions in this chat only. A fourth older submission is unavailable. | — | 27 |
| FR-U01-027 | Keep recall separate from execution | Only text returns. No attachment, submission or operation is triggered by recall. | — | 27 |
| FR-U01-028 | Revalidate recalled commands and mentions | On resubmission preserve command meaning and reject a stale Worker reference rather than dispatching to a new namesake. | — | 27 |

## Directing work and recovering from interruption

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-029 | Queue follow-ups in order | While A runs submit B and C. After normal completion B runs before C in the same conversation. | 17 | 31,35 |
| FR-U01-030 | Edit pending input | Only the revised message is dispatched. | 17 | 31 |
| FR-U01-031 | Remove pending input | The removed message is never dispatched. | 17 | 31 |
| FR-U01-032 | Steer an active turn | A correction is visibly pending until delivered at the next available point before further action. Completed effects remain unchanged. | 17,91 | 31 |
| FR-U01-033 | Stop immediately | Stop interrupts the turn without confirmation. The partial answer is marked interrupted. | 91 | 36 |
| FR-U01-034 | Discard the queue on Stop | Stop A with B and C pending. Neither executes. Recall still returns C then B. | 91 | 36,73 |
| FR-U01-035 | Suspend on a blocking inference failure | B and C remain queued. Neither reconnection nor a provider change alone resumes dispatch. No silent substitution occurs. | 17 | 37,40 |
| FR-U01-036 | Choose how to recover | In separate runs retry the interrupted request, proceed to the next message or clear the queue. Verify only the selected action occurs, subject to duplicate prevention. | 17 | 37 |
| FR-U01-037 | Distinguish a recoverable tool error from an outage | Neither an isolated recoverable tool failure nor a refusal automatically suspends the queue. | 17 | 38 |
| FR-U01-038 | Reset without deleting history | After confirmation discard queued messages, retain visible history and recall, and exclude prior context from automatic reuse. Check each outcome independently. | 56 | 40,44 |
| FR-U01-039 | Reject unsafe transitions | (a) Block reset and profile switching during a turn. (b) Block both during active Kanban participation. Between pilot turns verify (c) profile changes and (d) manual context reset against FR-U09-005. | 56 | 44 |
| FR-U01-040 | Switch profile only with an empty queue | A queued message blocks the switch. An allowed change resets the context. | 137 | 44 |

## Returning to earlier work

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-041 | Replay a selected question in place | (a) Reject a question preceding the latest reset. (b) Retain the selected question. (c) Remove later messages from history. (d) Remove them from context. (e) Rerun against current files. For preservation use FR-U01-043, not replay. | 31 | 44,50 |
| FR-U01-042 | Respect existing external effects | Replaying a question neither restores files nor grants permission to repeat prior actions. No branch is created automatically. | 31 | 48,50 |
| FR-U01-043 | Branch from a selected point (low priority) | The new chat starts at the chosen point. The original remains intact and no operation is replayed. | 31 | 52 |
| FR-U01-044 | Duplicate a whole chat (low priority) | The copy contains the full conversation. The original remains intact and no operation is replayed. | 31 | 52 |

## Finding and navigating conversations

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-045 | Assign an initial title | The title uses an excerpt of the first user message without an inference request. | 29 | 56 |
| FR-U01-046 | Preserve a manually assigned title | Rename a chat and continue working. The chosen title remains unchanged. | 29 | 56 |
| FR-U01-047 | Find chats by title | Sidebar search finds a matching title, including in the archived view. A body-only match is not a title hit. | 29 | 57,63 |
| FR-U01-048 | Filter conversations | Check project, no project, tags and archived status separately against known matching and nonmatching chats. | 29 | 57,63 |
| FR-U01-049 | Search within the current chat | Ctrl+F highlights retained user and assistant messages, including unloaded exchanges outside current context. Navigate matches in both directions. | — | 58 |
| FR-U01-050 | Exclude non-message material from chat search | Test a unique term present only in tool output, terminal logs, attachment content or image analysis. Each yields no match. | — | 58 |
| FR-U01-051 | Jump to a prior exchange | A side marker takes the user to the corresponding user message. | — | 59 |

## Archiving and deleting

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U01-052 | Archive manually | Archive a single eligible chat and then a selection. Other lifecycle actions do not offer bulk selection. | 32 | 63 |
| FR-U01-053 | Restore archived conversations | An archived chat is discoverable via the archive filter. Restoration returns it to active history without starting work. | 32 | 63 |
| FR-U01-054 | Prevent disposal of active work | Check archive and deletion separately during (a) a turn and (b) pending input. For delegated work apply FR-U09-005. | 32 | 63,68 |
| FR-U01-055 | Delete history while retaining files | History and individual notes disappear permanently. The individual directory and files remain intact. | 32,129 | 65 |
| FR-U01-056 | Require separate confirmation for full removal | Choosing full deletion opens a second dialog. No data has been removed yet. | 32 | 65 |
| FR-U01-057 | Inspect the directory before deletion | Open the individual workspace from the second dialog even when the active workspace is a project. No data changes. | 32,129 | 66,74 |
| FR-U01-058 | Cancel deletion | Cancel independently at either dialog. History, notes and files remain unchanged. | 32 | 65–66 |
| FR-U01-059 | Confirm full deletion | History, individual notes and the individual directory are permanently removed. No trash or restoration path is offered. | 32 | 66 |
| FR-U01-060 | Protect unrelated data | Exercise both deletion choices. Project files and profile notes survive each choice. | 32,129 | 68 |

## Reverse index — client to register

Numbers below are FR-U01 suffixes. The index covers only the conversation contribution to a need. For example, export on C32 belongs to U15, not to the deletion workflow.

| C | Client item | U01 records |
| --- | --- | --- |
| 15 | Start a standalone conversation or link it to an existing project. | 001, 002 |
| 16 | Attach documents, images or text excerpts and identify the files I want the assistant to work on. | 011, 012, 013, 015, 016, 018, 019 |
| 17 | Ask a follow-up question, correct a request already in progress or queue an instruction for later. | 029, 030, 031, 032, 035, 036, 037 |
| 18 | View and retrieve documents produced during the conversation. | 014 |
| 23 | Run several independent conversations about the same project with different assistants. | 003, 004, 005 |
| 24 | Link, move or detach a conversation without moving my files. | 006, 007, 008 |
| 29 | Name, organize, search and filter conversations, including archived ones. | 009, 045, 046, 047, 048 |
| 30 | Keep my drafts when switching between conversations. | 017 |
| 31 | Return to an earlier request or explore a different approach while preserving the original conversation. | 041, 042, 043, 044 |
| 32 | Archive, restore, export or delete a conversation. | 052, 053, 054, 055, 056, 057, 058, 059, 060 |
| 48 | Choose a model suited to the assignment and adjust its reasoning effort when that option is available. | 022 |
| 55 | Continue long conversations without losing important decisions or access to the original exchanges. | 023 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | 023, 038, 039 |
| 91 | Stop work or redirect it without waiting for it to finish. | 032, 033, 034 |
| 129 | Keep my working files when deleting a conversation. | 055, 057, 060 |
| 137 | Switch easily between conversations and access assistant settings from the current conversation. | 022, 040 |
| — | Inventory refinements without a direct client item | 010, 020, 021, 024, 025, 026, 027, 028, 049, 050, 051 |

## Boundaries for reconciliation

- **G1.3-C/R01–R03 — approved:** Apply [FR-U09-005](U09_Delegation.md) before profile changes, manual reset, rewind, branching, duplication, moves, archiving or deletion of the pilot chat. The ordinary replay and copy rules apply only once eligible. [Compaction](U06_Context_and_memory.md) retains its existing rules.

- **C31:** preserving the original is satisfied by branching or duplication. In-place replay is a distinct inventory capability that removes subsequent messages. Do not treat replay as a preservation test. Check both paths at G1.4.
- **U02 / U08 / U09:** review project moves with pending work, destination-only grants and unfinished missions. Test X → detached → Y and cancel full deletion (I74). Tags never confer permissions. R01, R03 and R05 remain applicable.
- **U03–U06:** check provider retry limits and uncertain outcomes, reset of one-off approvals and behavioral exceptions, retention of chat mode and chat grants on reset, and loss of additional grants on profile change. Prior messages may be retrieved explicitly, never historical instruction injections. A full duplicate copies individual notes independently; a branch uses notes at the split when available, otherwise none. Only the active runtime promises draft and recall retention.
- **U07:** apply the [lifecycle matrix](../../../old/baseline-e058b9c/Docs/G1/TOOLS_AND_SKILLS.md#lifecycle-reconciliation) to Stop, reset, rewind, copies, archive and deletion. Check process termination before archive or deletion. A copy never transfers running processes, live browser sessions, shared mutable temporary data or one-off approvals. Archive preserves files, history and notes, not temporary state. No automatic replay on restore.
- **U12 / U14 / U15:** distinguish diagnostics from message search. Validate preview and retrieval with supported files. Track export and cleanup of retained directories separately. See [final decisions](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md).

## Exclusions and evidence limits

- I9, I18, I20, I25: no requirement for pinned chats, extra classification folders, temporary chats, outgoing attachment previews, drafts across runtime exit, dictation or a reusable prompt library. This does not exclude additional workspace access under U02.
- I23, I40, I50, I57, I63: no guaranteed hot profile switch, paused queue after Stop, saved rewind snapshots, response variants, cross-chat full-text search or trash. Stop and a blocking outage must be exercised separately (I73).
- Capacity thresholds, timing guarantees and unavailable external capabilities have no invented targets. Other domains remain pending. This register does not claim exhaustive product coverage.
