# G1.3 · U07 — Tools and skills

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/TOOLS_AND_SKILLS.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Files and software

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-001 | Inspect workspace contents | List folders, inspect metadata and read whole or numbered partial content across encodings. Interpret images and documents only within route capabilities. | 64 | 15 |
| FR-U07-002 | Locate material | Exercise path, name and content filters, regular expressions, surrounding lines and paging. Incomplete results are marked. | 64 | 16 |
| FR-U07-003 | Navigate code | Where supported locate definitions, references, implementations and documentation. Identify text-only fallback without claiming semantic verification. | 77 | 16 |
| FR-U07-004 | Edit files | Demonstrate creation, insertion, replacement of selected or all occurrences, removal, appending and multi-file edits separately. | 64,77 | 17 |
| FR-U07-005 | Organize files and directories | Check copy, move, rename, delete, attributes, permissions and symbolic links in an authorized test area. | 64 | 18 |
| FR-U07-006 | Verify file collections | Inspect, create and extract an archive. Compare folders and verify file digests against known inputs. | 64 | 18 |
| FR-U07-007 | Protect existing work | Check intervening changes on demand. Prior observation protection defaults off. When enabled reject stale writes to existing files; preserve unrelated content, encoding and line endings. | 64 | 15,62 |
| FR-U07-008 | Report partial effects | After a failed edit continue only independent work. Distinguish success, failure and unattempted operations. No blanket rollback. | 120 | 63 |
| FR-U07-009 | Avoid unsafe retries | Check prior effects before repeating uncertain actions. If uncertainty persists pause and ask. Mark truncated, missing and unverified results. | 120 | 63,64 |
| FR-U07-010 | Review assistant edits | Group by turn, show files, line counts and differences without requiring Git. Do not attribute unrelated edits to the assistant. | 80 | 88 |
| FR-U07-011 | Use existing Git facilities | Check status, history, staging, commits, branches, remote synchronization, conflict resolution and recovery under applicable permissions. No implicit synchronization. | 80 | 23 |

## Execution and data

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-012 | Run existing tools | Choose an installed shell, working directory and variables. Inspect dependencies. Exercise interactive input, pipelines, conditionals and redirection separately. | 78 | 19 |
| FR-U07-013 | Inspect execution outcomes | Distinguish waiting from execution limits. Observe output and status for independent and persistent runs. | 78 | 19 |
| FR-U07-014 | Choose an isolated environment | Identify the supplied option or select a user-configured alternative. Display availability and actual restrictions, not configuration alone. | 115 | 20,67 |
| FR-U07-015 | Manage background work | Start without blocking, list, inspect output, provide input, wait, interrupt and recover finished results without relaunching. | 79 | 21 |
| FR-U07-016 | Follow without constant inference | Check completion and expected-output alerts. The model may request status without periodic automatic inference. | 79 | 21 |
| FR-U07-017 | Retain useful services | Switch chats and close the window. Useful services survive while the runtime runs. Silence alone does not trigger cleanup. | 79 | 21,65 |
| FR-U07-018 | Verify cleanup | Check ownership despite reused process identifiers. Verify termination after each attempt, stop on success, allow two more attempts after failure. Notify on persistent failure and block only the dependent transition. | 79 | 65 |
| FR-U07-019 | Transform structured data | Check calculations, filtering, matching, aggregation and export against known data. Preserve selected intermediate results across turns only when requested by the work. | 66 | 22 |
| FR-U07-020 | Work with relational data | Use SQLite as the interoperability reference, not as a product storage mandate. Evaluate independently on known test data: (a) schema discovery, (b) query, (c) creation, (d) mutation, (e) import, (f) export, (g) comparison, (h) integrity, (i) backup, (j) restore. Repeat applicable checks in user-supplied environments. | 66 | 25 |
| FR-U07-021 | Extract document content | Recover text from images and PDF pages, including scanned text using OCR. Check extracted tables against source values. | 65 | 24,37 |
| FR-U07-022 | Create reusable deliverables | Open generated reports, spreadsheets, charts, presentations and interactive files outside the chat. Check recalculation and document conversion separately. | 67 | 24 |
| FR-U07-023 | Manipulate PDF files | Check creation, editing, merging and splitting against page contents and order. | 67 | 24 |

## Online resources

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-024 | Search independent sources | Select a search provider independently of inference. Run filtered concurrent searches. Compare findings across pages and trace each finding to its source. | 71 | 31 |
| FR-U07-025 | Interact with dynamic pages | Navigate tabs, inspect elements, complete forms, handle dialogs, wait and capture screenshots. Check local application inspection separately. | 72 | 32 |
| FR-U07-026 | Share control of a dedicated browser | Take over and return control without exposing personal browser profiles, cookies or stored logins. | 72 | 32 |
| FR-U07-027 | End ephemeral sessions | Reuse a useful session within the same chat. Closing it clears logins, cookies and browsing data, not separately configured credentials. | 115 | 68 |
| FR-U07-028 | Access authorized services | Exercise distinct request methods, parameters and responses using permitted service access. | 73 | 33 |
| FR-U07-029 | Transfer files | Select destinations, upload or download in batches, observe progress, interrupt and verify integrity. Resume and cloud-specific operations depend on external integrations. | 73 | 34 |
| FR-U07-030 | Use occasional remote access (low priority) | Demonstrate an authorized one-off operation without requiring a remote primary workspace. | — | 35 |

## Skills and tools

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-031 | Create reusable skills | Browse, search, create, edit, attach resources and export a user skill. Enable independently by profile and invoke explicitly or through assistant selection. | 143,144 | 41 |
| FR-U07-032 | Fork a skill | Edit the fork without changing the original. No upstream change silently updates the independent fork. | 144 | 41 |
| FR-U07-033 | Control library changes | A proposed improvement remains a suggestion until explicitly requested. Test creation, editing and deletion separately. | 143 | 42 |
| FR-U07-034 | Import and maintain skills | Import local resources, URLs and Git sources. Updates to imported skills are manual. | 144 | 43 |
| FR-U07-035 | Check dependencies | Inspect the description before loading resources. Report missing dependencies without automatic installation. Associated scripts gain no extra rights. | 144 | 44 |
| FR-U07-036 | Select optional tools | Search by name or purpose, inspect origin and usage, and select individual tools per profile rather than per chat. | 42 | 48 |
| FR-U07-037 | Work with incomplete tool access | Distinguish disabled, unavailable and unauthorized tools. Continue useful independent work and disclose skipped checks. Retrieve available earlier results without replay. | 42,120 | 48,50,70 |

## User-directed work

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-038 | Follow actual progress | See pending, active and completed steps across turns and reopened chats. Assistant updates reflect the work performed. | 90 | 56 |
| FR-U07-039 | Adapt a task list | Reorder or remove a step and observe adaptation or a dependency warning. Additions and rewording use conversation. No completed effect is reversed. | 90 | 56 |
| FR-U07-040 | Approve a collaborative plan | Revise before approval and retain it in history. Minor adjustments stay within scope; material changes require renewed approval. Approval does not expand rights. | 88 | 57 |
| FR-U07-041 | Maintain an explicit objective | Set a Goal and verify it stays visible across turns with identifiable success criteria. A direct request takes priority; return afterward unless suspended or blocked. Require justification for completion or blockage. | 89 | 54,58 |
| FR-U07-042 | Control a Goal | Adjust, pause, resume or abandon without marking success. With a Plan, the Goal is its final step, not a competing loop. | 89 | 54,58 |

## Lifecycle

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-043 | Stop current work | Stop turn-bound work and suspend the Goal. Preserve intentionally maintained services subject to cleanup. | 91 | 76 |
| FR-U07-044 | Reset temporary work | Clear intermediate state and browser sessions. Keep TODO and Plan in history only. Suspend the Goal without automatically terminating useful independent services. | 56 | 77 |
| FR-U07-045 | Change work boundaries | (a) A profile change ends chat processes before switching and applies reset. On workspace change (b) end attached processes, (c) clear temporary state and (d) close browser sessions. Grant lifetime: FR-U08-014. | 24 | 78,79 |
| FR-U07-046 | Retain work across model changes | Keeping context retains processes and temporary state without automatically disclosing intermediate data to a new source. | 49 | 80 |
| FR-U07-047 | Rewind selectively | Retain valid earlier work only. Stop processes from undone turns, close browsing sessions, drop later task changes and suspend the Goal. Files remain current. | 31 | 81 |
| FR-U07-048 | Copy without sharing execution | Copy eligible task state independently and suspend copied Goals. No shared live processes, temporary state, sessions, one-off approvals or replay. | 31 | 82 |
| FR-U07-049 | End execution before disposal | Confirm termination before archive or deletion. Archive clears temporary and browser state but preserves files, history and notes. Restoration starts nothing. | 32 | 83 |
| FR-U07-050 | Shut down cleanly | Explicit quit ends owned processes including helpers, closes sessions and discards temporary state. No automatic replay or Goal resumption. | 163 | 21,84 |
| FR-U07-051 | Retain useful intermediate work | Switch chats and compact the original. Intermediate work stays with the original. Clearing temporary state does not delete explicit exports. | 66 | 66 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U07-052 | Process data larger than context | Filter before inference, sort, deduplicate and aggregate a known dataset larger than the context. Compare each result with the expected subset or totals. | 66 | 22 |
| FR-U07-053 | Start a clean calculation | Default runs are independent. Reset a retained session and check prior variables are absent without removing exported files. | 66 | 22 |
| FR-U07-054 | Preserve active skill content | Edit a shared skill during overlapping missions. Active participants retain actual content until released. The edit never grants permissions. | 144 | 41,69 |
| FR-U07-055 | Inspect service exchanges | Exercise request headers, parameters, body and response independently. Include authorized local service checks, REST, GraphQL and available streaming connections. | 73 | 33 |
| FR-U07-056 | Preserve valid earlier state on replay | Test a compatible processing environment and an incompatible one separately. Retain the former and reset the latter. Keep earlier useful services, not those launched in undone turns. | 91 | 81 |

## Reverse index — client to register

| C | Client item | U07 suffixes |
| --- | --- | --- |
| 24 | Link, move or detach a conversation without moving my files. | 045 |
| 31 | Return to an earlier request or explore a different approach while preserving the original conversation. | 047, 048 |
| 32 | Archive, restore, export or delete a conversation. | 049 |
| 42 | Choose each assistant’s tools, skills and responsibilities. | 036, 037 |
| 49 | Switch models during an assignment and decide what information to share with the new service. | 046 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | 044 |
| 64 | Find, read, compare, organize and edit files or folders, individually or in batches. | 001, 002, 004, 005, 006, 007 |
| 65 | Extract information from documents, images and PDF files. | 021 |
| 66 | Combine and analyze tables, data files and databases, including large datasets. | 019, 020, 051, 052, 053 |
| 67 | Produce reports, spreadsheets, charts, presentations and editable documents. | 022, 023 |
| 71 | Search the web, compare findings and trace them back to their sources. | 024 |
| 72 | Browse websites, fill in forms and let me take over whenever my input is needed. | 025, 026 |
| 73 | Exchange files and data with services I authorize. | 028, 029, 055 |
| 77 | Explore a project, understand how it works and make changes to its code. | 003, 004 |
| 78 | Run commands, scripts and tests with my existing tools, then review the results. | 012, 013 |
| 79 | Start, monitor and stop programs needed for an assignment. | 015, 016, 017, 018 |
| 80 | Review file changes and work with the version history of my projects. | 010, 011 |
| 88 | Develop a plan with the assistant and approve it before work begins. | 040 |
| 89 | Set a goal that stays visible throughout the conversation, change it or put it on hold. | 041, 042 |
| 90 | Track current and completed steps, reorder priorities or remove a step that is no longer needed. | 038, 039 |
| 91 | Stop work or redirect it without waiting for it to finish. | 043, 056 |
| 115 | Run selected tasks in an isolated environment and keep my personal browsing sessions private. | 014, 027 |
| 120 | Review actions taken, files changed and results obtained, including when only part of the work succeeded. | 008, 009, 037 |
| 143 | Turn a proven working method into a reusable skill and choose which assistants can use it. | 031, 033 |
| 144 | Create, import, adapt and share skills without losing the originals. | 031, 032, 034, 035, 054 |
| 163 | I want to close the window without interrupting an assignment. If I quit the application entirely, all activity must stop. When I return, I want to identify interrupted work and decide what to resume. | 050 |
| — | Inventory refinements | 030 |

## Boundaries for reconciliation

See original operation families for detailed variants. No integrated IDE, continuous watcher, native desktop control, remote primary workspace or native media suite. Annotation is not required. Skill marketplace, rollback and automatic dependency installation are excluded. Bundled isolation needs evidence. Preserve GF01–09 and U08 boundaries.
