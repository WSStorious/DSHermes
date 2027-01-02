# G1.3 · U13 — Settings

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Preferences

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U13-001 | Select startup preference | For new chats test project preference first, personal preference second and Default last. Existing chats never silently change profiles. | 43 | 20 |
| FR-U13-002 | Distinguish deletion from absence | After a referenced project preference is deleted, verify explicit Default fallback rather than treating it as never configured. | 43 | 20 |
| FR-U13-003 | Configure notifications | Change sounds and notification preferences independently. | 139 | 21 |
| FR-U13-004 | Search and reset preferences | Find an override and reset its section without resetting unrelated sections. | 150 | 21 |
| FR-U13-005 | Understand configuration effects | Identify invalid values before application and indicate changes needing restart or a new chat. | 150 | 21 |
| FR-U13-006 | Control application updates | Receive an availability notice and initiate installation from the application. | 153 | 22 |
| FR-U13-007 | Configure advanced controls | Check warned Debug controls for application-managed compaction and logging (U06 I17–18). Server behavior remains outside this setting. | 150 | U06:17,18 |
| FR-U13-008 | Choose prior observation protection | Verify the control starts off and can be enabled for existing-file writes (U07 I62). | 64 | U07:62 |
| FR-U13-009 | Select isolation preferences | Select the available reference or user-configured environment and inspect effective availability (U07 I20, I67). | 115 | U07:20,67 |

## Reverse index — client to register

| C | Client item | U13 suffixes |
| --- | --- | --- |
| 43 | Set a preferred assistant for everyday conversations or for a particular project. | 001, 002 |
| 64 | Find, read, compare, organize and edit files or folders, individually or in batches. | 008 |
| 115 | Run selected tasks in an isolated environment and keep my personal browsing sessions private. | 009 |
| 139 | Adjust the screen layout, appearance, sounds and notifications and retain my preferences. | 003 |
| 150 | Find a setting, distinguish my choices from default values and reset part of the configuration. | 004, 005, 007 |
| 153 | Receive application update notifications and choose when to install updates. | 006 |

## Boundaries for reconciliation

R06 applies. No dedicated first-run guide or preferences transfer. Review U06 debug settings, U07 observation protection and isolation preferences alongside these rows.
