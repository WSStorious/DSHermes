# G1.3 · U11 — Extensions

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Installation and scope

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U11-001 | Extend existing features | Add or replace tools, services, chat commands, panels or views. Demonstrate each feature type independently. | 145 | 7 |
| FR-U11-002 | Install external resources | Check personal and third-party extensions from local and Git sources separately. | 145 | 7 |
| FR-U11-003 | Connect MCP services | Exercise both local and remote service connections. | 145 | 7 |
| FR-U11-004 | Share an installation | Enable application features globally while allowing different profile tool selections. Activation grants no action rights. | 145 | 8 |
| FR-U11-005 | Review impact before changes | Show capabilities, required permissions, incompatibilities and affected profiles before proceeding. | 146 | 8 |
| FR-U11-006 | Disable without removing | Disable an installed extension and restore the built-in feature with prior settings. Verify removal separately. | 146 | 9 |

## Reverse index — client to register

| C | Client item | U11 suffixes |
| --- | --- | --- |
| 145 | Add or replace tools, services and interface features using my own extensions or those provided by others. | 001, 002, 003, 004 |
| 146 | See what access an extension requests and which assistants it affects. Disable it and restore the original feature. | 005, 006 |

## Boundaries for reconciliation

R07 applies. No marketplace, extension rollback or extension update requirement. U13 application updates are distinct.
