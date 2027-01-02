# G1.3 · U14 — Interface

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Workspace

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U14-001 | Switch conversations | Select another conversation from the sidebar and return without opening a second window. | 137 | 26 |
| FR-U14-002 | Work beside the conversation | Inspect project files, edit and save text, review agent changes and consult plans and tasks without leaving the conversation. | 138 | 26 |
| FR-U14-003 | Adjust current choices | Verify FR-U01-022 from the current conversation without navigating to global settings. This is a placement check, not an additional set of selectors. | 137 | 27 |
| FR-U14-004 | Discover commands | From the composer verify (a) discovery via FR-U01-024 and (b) reset confirmation via FR-U01-023. Reuse those outcomes. | 56,137 | 27 |
| FR-U14-005 | Handle long pastes | Apply FR-U01-011 at the current visible input height. Check the threshold against the visible area, not a fixed character count. | 16 | 27 |
| FR-U14-006 | Review Git action scope (low priority) | Before commit, push or pull distinguish branch and repository effects from the displayed project subtree. | 80 | 28 |
| FR-U14-007 | Choose appearance | Verify light, dark and system themes individually. | 139 | 29 |
| FR-U14-008 | Retain layout | Hide or resize a panel and verify that the chosen layout is restored. | 139 | 29 |

## Reverse index — client to register

| C | Client item | U14 suffixes |
| --- | --- | --- |
| 16 | Attach documents, images or text excerpts and identify the files I want the assistant to work on. | 005 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | 004 |
| 80 | Review file changes and work with the version history of my projects. | 006 |
| 137 | Switch easily between conversations and access assistant settings from the current conversation. | 001, 003, 004 |
| 138 | View or edit a text file alongside a conversation, compare changes and keep the plan within reach. | 002 |
| 139 | Adjust the screen layout, appearance, sounds and notifications and retain my preferences. | 007, 008 |

## Boundaries for reconciliation

No interactive terminal, parallel chat panes, separate chat windows, command palette or zoom requirement. Shared composer checks refer to U01, not an additional feature.
