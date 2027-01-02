# G1.3 · U09 — Delegation

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/DELEGATION.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Parallel assistance

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U09-001 | Delegate independent tasks | Run several subagents concurrently while the pilot continues work and follows progress. | 95 | 7 |
| FR-U09-002 | Collect contributions | Return findings and available deliverables to the pilot. Subagent model choice need not match the pilot. | 95,126 | 8 |
| FR-U09-003 | Bound a subagent intervention | A completed subagent is not reused for follow-up and cannot delegate recursively. | 95 | 9 |

## Direct specialist assignments

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U09-004 | Choose a specialist | Use either an explicit choice or pilot selection. One direct assignment per chat permits another chat to delegate independently. | 96 | 13 |
| FR-U09-005 | Protect the pilot conversation during delegation | For each active delegation or suspended Kanban mission, including between pilot turns, independently block (a) archiving, (b) deletion, (c) movement, (d) pilot profile changes, (e) manual context reset, (f) rewind, (g) branching and (h) duplication. Apply G1.3-C/R01–R04 below. | 96 | 15 |
| FR-U09-006 | Request follow-up | Questions return with the report. Only then can the pilot ask that specialist to continue from prior work. | 98 | 17 |
| FR-U09-007 | Change specialists | Create a new mission carrying useful results rather than transferring a live assignment. After shutdown an interrupted direct assignment needs a new mission. | 96 | 19 |
| FR-U09-008 | Receive a deliverable independently | A Worker can deliver a file without modifying the pilot’s project. | 126 | 33 |

## Kanban missions

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U09-009 | Organize one mission | Arrange dependent cards and run independent steps concurrently, including the same profile where Worker capacity permits. | 97 | 25 |
| FR-U09-010 | Supply information during work | The pilot can add information through an active card comment before delivery. This is not live steering of direct missions. | 97 | 26 |
| FR-U09-011 | Reserve acceptance decisions | Delivery alone does not release dependent work. Check pilot acceptance, correction requests and a user-reserved decision separately. | 98 | 27 |
| FR-U09-012 | Inspect the board | Review state, dependencies, reports and delivered files by card. | 97,126 | 28 |
| FR-U09-013 | Intervene in a mission | Check pause, explicit resume, card stop and reassignment independently. | 97 | 28 |
| FR-U09-014 | Recover recorded progress | After shutdown no work restarts automatically. An explicit request resumes the Kanban mission from recorded progress. | 163 | 28 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U09-015 | Delegate without project setup | Exercise parallel subagents, direct specialists and Kanban separately from standalone and project chats. None requires a separate user-managed Worker conversation. | 95,96,97 | 3 |
| FR-U09-016 | Route exchanges through the pilot | The pilot carries the mandate and constraints. No direct messaging is introduced between ordinary chats or between specialists. | 96 | 21 |
| FR-U09-017 | Keep the pilot available | While a direct specialist is working, the user can still talk to the pilot and the pilot can continue unrelated work. | 96 | 13 |

## Reverse index — client to register

| C | Client item | U09 suffixes |
| --- | --- | --- |
| 95 | Delegate research or checks in parallel without managing each conversation separately. | 001, 002, 003, 015 |
| 96 | Choose a specialist myself or let the lead assistant select a suitable one. | 004, 005, 007, 015, 016, 017 |
| 97 | Organize a complex assignment into tasks, see how they depend on each other and distribute the work among several assistants. | 009, 010, 012, 013, 015 |
| 98 | Review contributions, request corrections and decide which steps require my personal approval. | 006, 011 |
| 126 | Find reports and deliverables from completed assignments. | 002, 008, 012 |
| 163 | I want to close the window without interrupting an assignment. If I quit the application entirely, all activity must stop. When I return, I want to identify interrupted work and decide what to resume. | 014 |

## Boundaries for reconciliation

- **G1.3-C/R01–R03 — approved extension of I15.** Apply FR-U09-005 to active subagents, direct specialist assignments and Kanban missions. To regain access before completion, the user must explicitly stop the active delegation. A stop request alone is not termination. Verify that stopping one of several delegations does not release the others. When none remain active, recheck ordinary eligibility, including active turns and queued input.
- **G1.3-C/R04 — approved.** Pausing a Kanban mission preserves all eight protections. Verify that resuming it does not lift them either. Completion or effective abandonment releases only that mission’s protection. Check for other active delegations and suspended missions before allowing any transition. Stopping one card is not abandoning the mission.
- Keep history readable, allow exchanges with the pilot and preserve interruption controls. Compaction follows [U06](U06_Context_and_memory.md); this rule neither enables manual compaction during active Kanban work nor prevents automatic compaction.

R03 and R11 apply. No direct messaging between unrelated chats, nested subagents, dedicated intervention log or separate blockers view. Reconcile Worker storage later. Test direct and Kanban recovery separately.
