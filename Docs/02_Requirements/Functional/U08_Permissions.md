# G1.3 · U08 — Permissions

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/PERMISSIONS.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Authority

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U08-001 | Set autonomy by conversation | Compare Workspace Write limited to workspace and grants, Auto assessing risk, and Full Access without ordinary approval prompts. Full Access never creates OS rights or overrides instructions. | 112 | 7,11,12,13 |
| FR-U08-002 | Extend rather than cap access | A read-only additional folder grants access under Workspace Write but does not reduce broader Full Access rights. | 113 | 15 |
| FR-U08-003 | Grant only the requested scope | (a) A file request covers only that file. (b) A folder request covers only that folder. (c) Read access does not confer write access. For the approval choices see FR-U08-016. | 114 | 19 |
| FR-U08-004 | Inspect before deciding | Review operation, target, reason, risk, consequences and applicable command. Silence, timeout and clarification are not authorization. | 114 | 20 |
| FR-U08-005 | Respect refusal | No identical repeat or alternate route to evade denial. Continue independent work. Revisit only when circumstances change or the user requests it. | 114 | 21 |
| FR-U08-006 | Distinguish access and sensitive actions | Writable scope alone is not blanket consent to destructive or externally consequential actions. Evaluate mode and mandate separately. | 113,114 | 22 |

## Services and delegation

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U08-007 | Recognize outgoing disclosure | Distinguish ordinary public research from authentication and sending workspace information, including through search queries. | 73 | 26 |
| FR-U08-008 | Manage service credentials | Add, edit and remove service-bound credentials or authenticate manually. An authenticated session alone never authorizes acting on a service. | 113 | 28 |
| FR-U08-009 | Detect unavailable isolation | Show requested versus actual protection. Never silently execute without the isolation requested. | 115 | 30 |
| FR-U08-010 | Preserve subagent rights | A subagent has the main agent’s permission scope, not an independently chosen higher level. | 95 | 34 |
| FR-U08-011 | Respect specialist rights | A specialist uses its own profile permissions, even if broader. Forward explicit restrictions. Never delegate to evade refusal. | 96 | 35 |

## Grant lifetime

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U08-012 | Withdraw grants | Inspect, revoke one or revoke all additional grants. Future operations respect revocation immediately; an operation already engaged may finish. | 114 | 41 |
| FR-U08-013 | Preserve valid chat grants | Switch chats, compact, reset, restart and rewind independently. Grants survive; rewind never restores revoked rights. Reset cancels single-use approvals. | 114 | 42 |
| FR-U08-014 | Invalidate additional access | A profile or workspace change clears additional grants. Changing profile preserves the visible chat mode. | 112,114 | 42 |
| FR-U08-015 | Copy valid grants independently | Branches and duplicates copy only current chat grants. Later revocations do not synchronize. No one-off approval is copied. | 31,114 | 43 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U08-016 | Bind a one-off decision | For both resource and sensitive-action prompts test (a) allow once, (b) allow for this chat and (c) deny. Each approval binds only the requested action and scope. Standing extensions use additional folders. | 114 | 19 |
| FR-U08-017 | Prevent grant resurrection | Revoke a chat grant before rewind, branching and duplication. Check each resulting scope independently. None may restore the revoked grant. | 114 | 42,43 |

## Reverse index — client to register

| C | Client item | U08 suffixes |
| --- | --- | --- |
| 31 | Return to an earlier request or explore a different approach while preserving the original conversation. | 015 |
| 73 | Exchange files and data with services I authorize. | 007 |
| 95 | Delegate research or checks in parallel without managing each conversation separately. | 010 |
| 96 | Choose a specialist myself or let the lead assistant select a suitable one. | 011 |
| 112 | Adjust how independently my assistants can act to suit the sensitivity of the work. | 001, 014 |
| 113 | Choose which files, folders and services they can access, distinguishing permission to view from permission to edit. | 002, 006, 008 |
| 114 | Understand the consequences of an action before approving it once or for the conversation. Be able to withdraw that approval. | 003, 004, 005, 006, 012, 013, 014, 015, 016, 017 |
| 115 | Run selected tasks in an isolated environment and keep my personal browsing sessions private. | 009 |

## Boundaries for reconciliation

No selected initial mode, N2 algorithm, mandatory universal confirmation matrix or guaranteed confinement. Live mode switching remains open. Distinguish service credentials from permission to authenticate. Test R01 and R02 with U03 and U09.
