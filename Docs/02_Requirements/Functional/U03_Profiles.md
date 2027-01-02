# G1.3 · U03 — Profiles

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/PROFILES.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Identity and creation

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U03-001 | Separate Chat and Worker roles | Only Chat profiles start conversations; only Workers receive Kanban assignments. Change type through a clone, not in place. | 41 | 11,12,15 |
| FR-U03-002 | Require a usable model | A Chat profile may remain unconfigured until first send. A Worker without a model cannot start, including after cloning. | 41 | 13 |
| FR-U03-003 | Identify profiles reliably | Reject case-only duplicates within a type. Distinguish same-name profiles across types. Renaming preserves identity; name reuse does not restore links. | 41 | 17 |
| FR-U03-004 | Create a blank profile | Check for no specific guidance, optional selections or preselected model. The functioning core remains available. | 41 | 21 |
| FR-U03-005 | Clone configuration independently | Show permissions before confirmation. Compare guidance, tools, skills, base model and initial mode. Editing the source later leaves the clone unchanged. | 41,42 | 22 |
| FR-U03-006 | Keep clone data separate | Copy applicable memory settings, not notes. A Worker clone has no memory. | 54 | 22 |
| FR-U03-007 | Use and customize Default | Default is an available Chat profile that can be customized or copied but not renamed or deleted. | 40 | 23 |
| FR-U03-008 | Restore Default | Require confirmation. Remove added selections and restore available defaults without deleting library resources or changing clones. Report unavailable bundled skills without automatic download. | 40 | 24 |

## Active work and recovery

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U03-009 | Initialize chat choices | New chats receive initial model and mode choices. Subsequent default edits do not override existing chat choices. | 43,112 | 28 |
| FR-U03-010 | Preserve active configuration | Change a shared resource during overlapping Kanban work. The participating instance stays stable until all its work ends. An independent idle instance is not frozen. | — | 30,67 |
| FR-U03-011 | Reload after reset or profile change | Retain history, files, working area, model and mode. Reload current applicable guidance and selections without old injections or automatic execution. | 56 | 34,35,37 |
| FR-U03-012 | Retrieve prior material explicitly | Request a retained result after reset without replaying the original action. Rewind cannot cross the reset boundary. | 55 | 39 |
| FR-U03-013 | Confirm profile deletion | When work blocks deletion offer cancellation or forced stop and deletion. A stop request alone is not proof of termination. | — | 43 |
| FR-U03-014 | Recover affected chats | Retain history and require explicit replacement before sending. Notify and revert affected project preferences to Default for new chats. | 43 | 45 |
| FR-U03-015 | Handle orphaned schedules | (a) List affected schedules. (b) Deletion of their configurations starts unchecked. (c) Explicit opt-in deletes those configurations. Retained schedules follow FR-U10-008. | 103 | 46 |
| FR-U03-016 | Select skills per profile | Disabling a shared skill in one profile leaves another profile’s selection intact. | 42 | 50 |
| FR-U03-017 | Protect library resources | Bundled skills can be disabled but not deleted. Show affected profiles before confirming deletion of a user skill. | 144 | 52 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U03-018 | Limit post-reset retrieval | Exclude prior reasoning, instruction injections, internal summaries and runtime metadata from history retrieval. Test each independently. | 55 | 39 |
| FR-U03-019 | Distinguish tool results from ordinary history | Only a targeted technical request retrieves an available earlier tool result. It never grants authority or repeats execution. | 55 | 39 |

## Reverse index — client to register

| C | Client item | U03 suffixes |
| --- | --- | --- |
| 40 | Start with a general-purpose assistant that is ready to use. | 007, 008 |
| 41 | Create, customize and duplicate specialist assistants for tasks such as writing, software development or review. | 001, 002, 003, 004, 005 |
| 42 | Choose each assistant’s tools, skills and responsibilities. | 005, 016 |
| 43 | Set a preferred assistant for everyday conversations or for a particular project. | 009, 014 |
| 54 | Choose what my assistants can remember between conversations. Review, correct or delete their notes. | 006 |
| 55 | Continue long conversations without losing important decisions or access to the original exchanges. | 012, 018, 019 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | 011 |
| 103 | Manage automations independently of projects: edit them, pause them or run them on demand. | 015 |
| 112 | Adjust how independently my assistants can act to suit the sensitivity of the work. | 009 |
| 144 | Create, import, adapt and share skills without losing the originals. | 017 |
| — | Inventory refinements | 010, 013 |

## Boundaries for reconciliation

No dynamic inheritance from Default or delayed deletion requirement. Exact shipped selections and configuration stability mechanisms remain open. Cross-check U08 permissions and U10 schedules.
