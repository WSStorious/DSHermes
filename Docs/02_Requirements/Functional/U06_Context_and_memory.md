# G1.3 · U06 — Context and memory

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/CONTEXT_AND_MEMORY.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Context visibility and capacity

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U06-001 | Distinguish context from history | Compare current occupancy with cumulative usage after compaction. Unavailable measurements remain unknown. | 55,121 | 7,9 |
| FR-U06-002 | Inspect a turn | Review individual requests and available instructions, messages, summaries, notes, attachments and tool material. Do not infer hidden content. | 120 | 10 |
| FR-U06-003 | Inspect long tool sequences | Expand grouped calls and inspect their individual details. | 120 | 11 |
| FR-U06-004 | Maintain usable context | Automatic compaction starts enabled, including in active Kanban work. Check native capabilities separately from preventive controls. | 55 | 15,17,18 |
| FR-U06-005 | Set preventive thresholds | Where the application is responsible and measurements reliable, verify the configurable 80% default. Unknown usage does not imply a measured threshold. | 55 | 18 |
| FR-U06-006 | Request manual compaction | Allow a separate manual action when idle. Block it during a turn or active Kanban work. A model change alone does not trigger it. | 55 | 18 |
| FR-U06-007 | Retain visible history | After compaction earlier exchanges remain readable and the compaction event can be expanded. | 55 | 19,22 |
| FR-U06-008 | Recover from invalid compaction | Reject empty or invalid output, report the failure, preserve prior context and keep an unresolved overflow warning visible. | 55 | 20 |

## Continuity

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U06-009 | Resume deliberately | Reopening after controlled exit shows the last exchange without a new inference. On request recheck relevant changed facts before continuing. | 163 | 26 |
| FR-U06-010 | Export a handoff | (a) Produce a local Markdown handoff from current context. (b) Do not fetch a separate notebook. (c) Do not open or populate another conversation. (d) Do not publish automatically. See FR-U06-031 for exclusions. | 56 | 28,30 |

## Notes and ownership

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U06-011 | Disable memory | Stored notes survive disabling but the pilot cannot consult them. Notes are not operating instructions. | 54 | 34,38 |
| FR-U06-012 | Select the notes in scope | Compare chat-only and profile-wide access. Switching between them does not copy, merge or migrate notes. | 54 | 39,40,42 |
| FR-U06-013 | Control new entries | A permitted individual entry is traceable. A persistent addition requires approval of the exact proposal. Task techniques do not silently become preferences. | 54 | 46,50 |
| FR-U06-014 | Review proposed changes | Agent corrections, removals and reorganization require prior approval. A contradictory current fact takes precedence and triggers a proposal, not a silent edit. | 54 | 51,53 |
| FR-U06-015 | Manage capacity | Show character usage. At capacity refuse excess agent writes and propose specific reductions. Direct user edits are not subject to this agent cap. | 54 | 53 |
| FR-U06-016 | Review and maintain notes | Identify actor, action, time and scope. Archived documents are not editable through the product until restoration. | 54 | 55,57 |
| FR-U06-017 | Isolate Worker missions | Workers have context and compaction but no profile memory. Changes to memory settings do not take effect during active participation. | 54 | 61,62 |
| FR-U06-018 | Preserve ownership on copies | A duplicate gets independent individual notes. A branch gets split-point notes if available, otherwise none. Profile clones transfer no notes. | 31,54 | 63 |
| FR-U06-019 | Keep ownership boundaries | Chat deletion concerns only its notes, profile deletion only its own. Concurrent edits must not silently overwrite another writer. | 54 | 64 |
| FR-U06-020 | Manage documents directly | Find active and disabled documents, open folders and edit plain text. Clearing all notes requires confirmation. | 54 | 55 |
| FR-U06-021 | Preserve only compatible material | Change source while retaining context. Rebuild from eligible material since reset without forwarding incompatible opaque content. | 49 | 21 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U06-022 | Start with memory disabled | Verify Default and a newly created blank Chat profile separately. Neither starts with memory enabled. No project notebook is introduced. | 54 | 34 |
| FR-U06-023 | Warn before profile-wide sharing | On activation explain that profile notes apply across conversations and projects. | 54 | 40 |
| FR-U06-024 | Preserve notes without automatic injection | Reopen the chat after a normal restart or reset. Individual notes remain available for consultation but are not automatically inserted. | 54 | 39,42 |
| FR-U06-025 | Respect consultation timing | An edit can affect the next authorized consultation, in other chats from their next turn. It never modifies an already sent request. | 54 | 42 |
| FR-U06-026 | Limit generative compaction to the active route | When native handling is insufficient, verify the same model, connection and account are used. A local chat never falls back to remote inference. | 55 | 15 |
| FR-U06-027 | Avoid competing compactions | Check native and application handling do not duplicate automatic work. Normal quota applies and any known additional usage is visible. | 55,121 | 15 |
| FR-U06-028 | Preserve the basis for continuing work | Check objective, decisions, constraints, results, references, rejected hypotheses, blockers and unfinished tasks separately. Original exchanges take precedence over a conflicting summary. | 55 | 19 |
| FR-U06-029 | Preserve the effective operating context | Instructions, configuration and necessary tool definitions survive independently of generated summaries. A summary grants no authority. | 55 | 19 |
| FR-U06-030 | Count individual calls | A group with repeated use of the same tool shows the number of calls, not the number of distinct tools. | 120 | 11 |
| FR-U06-031 | Respect handoff boundaries | Verify no prior reasoning or instruction injection appears. Pre-reset visible material requires explicit retrieval and tool output requires targeted retrieval. | 56 | 30 |

## Reverse index — client to register

| C | Client item | U06 suffixes |
| --- | --- | --- |
| 31 | Return to an earlier request or explore a different approach while preserving the original conversation. | 018 |
| 49 | Switch models during an assignment and decide what information to share with the new service. | 021 |
| 54 | Choose what my assistants can remember between conversations. Review, correct or delete their notes. | 011, 012, 013, 014, 015, 016, 017, 018, 019, 020, 022, 023, 024, 025 |
| 55 | Continue long conversations without losing important decisions or access to the original exchanges. | 001, 004, 005, 006, 007, 008, 026, 027, 028, 029 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | 010, 031 |
| 120 | Review actions taken, files changed and results obtained, including when only part of the work succeeded. | 002, 003, 030 |
| 121 | Track usage, quotas and spending by conversation, model or provider when the information is available. | 001, 027 |
| 163 | I want to close the window without interrupting an assignment. If I quit the application entirely, all activity must stop. When I return, I want to identify interrupted work and decide what to resume. | 009 |

## Boundaries for reconciliation

Note size limit remains open. Do not add expiry, autonomous note consolidation, automatic chat creation or crash recovery. Validate actual compaction evidence at G3.
