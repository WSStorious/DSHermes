# G1.3 · U12 — Supervision

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Supervision and diagnostics

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U12-001 | Inspect service status | Identify unavailable providers, tools and extensions individually. | 119 | 13 |
| FR-U12-002 | Find work needing attention | Blocked or waiting conversations show a status beside their name. Automation alerts remain independent. | 119 | 13 |
| FR-U12-003 | Inspect effective settings | Identify actual profile, provider, model, changes, effective instructions, permissions and tools rather than relying on current preferences alone. | 120 | 14 |
| FR-U12-004 | Review activity | Follow actions, inputs, outputs, errors, retries and fallbacks in sequence. Historical instruction records remain diagnostic only. | 120 | 14 |
| FR-U12-005 | Compare consumption | For each period and grouping (conversation, provider, model, total), check reported (a) usage, (b) cache, (c) cost, (d) quota, (e) latency and (f) duration separately. Apply QR-006 to unavailable measurements. | 121 | 15 |
| FR-U12-006 | Diagnose configuration | Test provider and service connections, validate settings and identify missing elements separately. | 151 | 16 |
| FR-U12-007 | Share a diagnostic report | Export a report with secrets removed. Verify with a harmless test marker, not actual credentials. | 152 | 16 |

## Reverse index — client to register

| C | Client item | U12 suffixes |
| --- | --- | --- |
| 119 | Spot conversations that need my attention and understand what is blocking progress. | 001, 002 |
| 120 | Review actions taken, files changed and results obtained, including when only part of the work succeeded. | 003, 004 |
| 121 | Track usage, quotas and spending by conversation, model or provider when the information is available. | 005 |
| 151 | Test connections and identify settings that prevent an assistant or service from working properly. | 006 |
| 152 | Share a diagnostic report without revealing my credentials. | 007 |

## Boundaries for reconciliation

No separate attention dashboard, global process directory, profile statistics or log search requested. Measurement coverage depends on the provider.
