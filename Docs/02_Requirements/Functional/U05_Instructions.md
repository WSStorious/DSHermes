# G1.3 · U05 — Instructions

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INSTRUCTIONS.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Sources and availability

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U05-001 | Distinguish applicable guidance | (a) Set user-wide rules in DSHERMES.md. (b) Define the selected assistant’s responsibilities in SOUL.md. (c) Set project rules in the primary-root AGENTS.md. (d) Distinguish each applicable source from common guidance. Standalone chats require no project source. | 42,53 | 11,12,13,14 |
| FR-U05-002 | Distinguish blank from missing guidance | A blank file contributes nothing. Missing, unreadable or incorrectly encoded sources produce a warning, not silent replacement or recreation. | 53 | 18,19 |
| FR-U05-003 | Block a missing profile source | An absent or unreadable SOUL.md blocks the affected Chat turn or Worker mission. Other source errors alone do not block work. | 53 | 19 |
| FR-U05-004 | Respect active configuration | An edit saved during a frozen assignment does not replace its effective guidance mid-assignment. | 53 | 20 |

## Authority and inspection

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U05-005 | Inspect the prescribed precedence | Check guidance orders common system rules, explicit user exception, global, profile and project rules in descending order. | 53 | 25 |
| FR-U05-006 | Restrict exceptions | An ordinary conflict calls for clarification. An explicit exception is limited to the specified request and neither overrides system rules nor edits persistent instructions. | 53 | 25 |
| FR-U05-007 | Resolve ambiguous instructions | A blocking same-level conflict is referred to the user. Assess behavior with representative cases, not a claim of guaranteed model compliance. | 53 | 27 |
| FR-U05-008 | Keep authority independent | (a) Instructions cannot expand runtime rights. (b) Summaries cannot expand rights. For agent edits of instruction files apply CON-008. | 112,114 | 29,31 |
| FR-U05-009 | Separate Worker guidance | Receiving a project path does not automatically attach the project’s instructions to a Worker. | 53,96 | 33 |
| FR-U05-010 | Inspect actual instructions | Read collapsed, read-only entries containing sent text rather than unsent edits or assumed provider internals. Distinguish missing sources from empty ones. | 53,120 | 37 |
| FR-U05-011 | Distinguish historical injections | A later injection supersedes the earlier visible version. Prior records are not reusable conversational instructions. | 120 | 39 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U05-012 | Initialize guidance safely | Check creation of blank global and blank profile files separately. Preserve existing contents and exclude editor hints from saved instructions. | 53 | 18 |
| FR-U05-013 | Surface material contradictions | The assistant identifies a material contradiction and proposes a resolution even when not authorized to act. A proposal grants no permission. | 53 | 5 |
| FR-U05-014 | Resolve uncertain authority | After compaction, ask again if the original scope or authorization is unclear. Retrieving earlier exchanges never reactivates invalidated exceptions. | 53 | 31 |
| FR-U05-015 | Separate diagnostic history | Unchanged guidance is not repeated as new chat content. Superseded records stay diagnostic, excluded from both automatic context and explicit conversation retrieval. | 120 | 39 |

## Reverse index — client to register

| C | Client item | U05 suffixes |
| --- | --- | --- |
| 42 | Choose each assistant’s tools, skills and responsibilities. | 001 |
| 53 | Set general instructions and rules for a particular assistant or project, and see which instructions actually apply. | 001, 002, 003, 004, 005, 006, 007, 009, 010, 012, 013, 014 |
| 96 | Choose a specialist myself or let the lead assistant select a suitable one. | 009 |
| 112 | Adjust how independently my assistants can act to suit the sensitivity of the work. | 008 |
| 114 | Understand the consequences of an action before approving it once or for the conversation. Be able to withdraw that approval. | 008 |
| 120 | Review actions taken, files changed and results obtained, including when only part of the work succeeded. | 010, 011, 015 |

## Boundaries for reconciliation

Review compliance through representative model evaluation. No semantic detector or guaranteed model obedience. U08 owns enforcement, U12 diagnostic access.
