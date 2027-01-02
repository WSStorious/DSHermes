# G1.3 · U15 — Data

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Storage and exports

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U15-001 | Inspect space usage | Compare storage by category rather than only a total. | 128 | 33 |
| FR-U15-002 | Preview manual cleanup | Select caches, temporary data, diagnostics, historical instruction records, tool details and completed work files separately. Preview distinguishes selected data from retained deliverables. | 128 | 33 |
| FR-U15-003 | Clean retained directories | An individual folder kept after chat deletion can be selected for cleanup. A project folder is never disposable chat storage. | 128,129 | 33 |
| FR-U15-004 | Respect note ownership | Check note ownership against FR-U01-055, FR-U01-059 and FR-U01-060. The retained-files choice never preserves individual notes. Neither choice deletes profile notes. | 32,129 | 34 |
| FR-U15-005 | Recover past work | Find mission reports and delivered files from retained conversations after cleaning intermediate data. | 126 | 35 |
| FR-U15-006 | Export readable exchanges | Read the export outside the application. Toggle independently: (a) mission reports, (b) tool calls, (c) results, (d) attachments. Verify exclusions of (e) secrets and (f) internal instructions. Handoff is a separate action under FR-U06-010. | 32,127 | 35 |

## Reverse index — client to register

| C | Client item | U15 suffixes |
| --- | --- | --- |
| 32 | Archive, restore, export or delete a conversation. | 004, 006 |
| 126 | Find reports and deliverables from completed assignments. | 005 |
| 127 | Choose what to include in a readable export of a conversation. | 006 |
| 128 | See how much storage is in use, select data for cleanup and preview what will be deleted. | 001, 002, 003 |
| 129 | Keep my working files when deleting a conversation. | 003, 004 |

## Boundaries for reconciliation

R05, R08 and R09 apply. No scheduled cleanup, built-in backup or profile transfer. Database operations under U07 are not application backup.
