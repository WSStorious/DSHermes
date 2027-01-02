# G1.3 · U02 — Projects

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/PROJECTS.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Project identity and access

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U02-001 | Register a local folder | (a) Select a local folder with or without Git and edit the suggested name. (b) Verify the project groups its attached chats, configured folders and primary-root instructions without mixing in those of a different project. | 22 | 7,9,11,28 |
| FR-U02-002 | Rename a project | The displayed name changes; the folder path stays unchanged. | 22 | 7 |
| FR-U02-003 | Avoid duplicate roots | Selecting a registered root offers the existing project. A nested root remains eligible for a separate project. | 22 | 7 |
| FR-U02-004 | Extend access to selected folders | Add a folder on another drive. Under Workspace Write it starts read-only; siblings remain outside the grant. | 113 | 9,11 |
| FR-U02-005 | Change an additional grant | Choose read-write for one folder. Neither the primary directory nor the instruction source changes. | 113 | 11 |
| FR-U02-006 | Prevent moves during work | Attempt attachment, movement and detachment during a turn and again with queued input. Each is blocked. | 24 | 17 |
| FR-U02-007 | Replace the primary directory | Any affected busy chat blocks replacement. When idle, review retained additional folders and confirm their access levels. | 22 | 18 |
| FR-U02-008 | Continue reading after root loss | History remains accessible, new turns are blocked and reconnection, replacement and detachment are offered. | 22 | 19 |
| FR-U02-009 | Recover with queued input | Explicitly clear pending messages without the root. Reconnection alone does not dispatch work. | 22 | 20 |
| FR-U02-010 | Handle loss of an extra folder | Warn, preserve the grant configuration and continue with available folders. | 113 | 21 |

## Project preferences and lifecycle

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U02-011 | Identify projects by color | An optional color can be selected without changing membership. | — | 25 |
| FR-U02-012 | Set a preferred Chat profile | Only new chats inherit the choice. Incoming chats retain their profile. No project model overrides it. | 43 | 26 |
| FR-U02-013 | Initialize project guidance safely | Create an empty AGENTS.md only when absent at the primary root. Existing or unreadable files remain intact. | 53 | 27 |
| FR-U02-014 | Edit project guidance | Deliberate edits are possible. No ancestor, nested or additional folder becomes a source merely by navigation. | 53 | 27,28 |
| FR-U02-015 | Hide and reveal a project | The project and its chats disappear and reappear together. Files are unaffected. | 25 | 34 |
| FR-U02-016 | Block disruptive changes | While a turn or queue is active, both hiding and removal are unavailable. | 25 | 34 |
| FR-U02-017 | Remove an eligible project | (a) Refuse removal with a non-archived chat. (b) Archived chats stay archived. (c) Restoration after removal has no project even after path reuse. File protection: FR-U02-024. | 25 | 35,36 |
| FR-U02-018 | Restore within a hidden project | Ask before restoring. Confirmation keeps project membership without revealing the project. | 32 | 37 |

## Version control

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U02-019 | Opt into Git per project | Initially disabled. Enabling does not initialize or synchronize a repository. | 80 | 41 |
| FR-U02-020 | Inspect local changes | Without network access show repository, branch and change status. Compare staged and unstaged changes together against HEAD. | 80 | 43 |
| FR-U02-021 | Respect a repository subtree | Differences exclude changes outside the selected subtree. Branch-wide operations never appear limited to that view. | 80 | 43,45 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U02-022 | Reach nested project files | Under Workspace Write, a parent root includes its descendants even when a nested folder is also a project. | 113 | 9 |
| FR-U02-023 | Bound a child workspace | With no extra grants, selecting the child grants no access to its parent or siblings. | 113 | 9 |
| FR-U02-024 | Preserve files on removal | Check primary files, root instructions and additional folders remain on disk independently after project removal. | 25 | 35 |
| FR-U02-025 | Keep authorized Git use independent | Disable project Git integration. Authorized Git commands and assistant edit comparisons remain available. | 80 | 41 |

## Reverse index — client to register

| C | Client item | U02 suffixes |
| --- | --- | --- |
| 22 | Keep each project’s conversations, folders and working instructions together. | 001, 002, 003, 007, 008, 009 |
| 24 | Link, move or detach a conversation without moving my files. | 006 |
| 25 | Hide a project or remove it from the application without deleting its contents. | 015, 016, 017, 024 |
| 32 | Archive, restore, export or delete a conversation. | 018 |
| 43 | Set a preferred assistant for everyday conversations or for a particular project. | 012 |
| 53 | Set general instructions and rules for a particular assistant or project, and see which instructions actually apply. | 013, 014 |
| 80 | Review file changes and work with the version history of my projects. | 019, 020, 021, 025 |
| 113 | Choose which files, folders and services they can access, distinguishing permission to view from permission to edit. | 004, 005, 010, 022, 023 |
| — | Inventory refinements | 011 |

## Boundaries for reconciliation

No project archive, automatic hiding, project icon, message prediction or native worktree management. U01 and U09 constrain moves; U14 owns Git controls.
