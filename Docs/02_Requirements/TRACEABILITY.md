# G1.3 — Requirements register — approved baseline

**G1.3 approved: 319 functional requirements, 44 quality objectives and 9 constraints.** All 68 client list items have references. Semantic coverage remains to be evaluated through G1.4. Start from the [client brief](../../CDC/EN/DSHermes-CDC-Client-EN.md) and [reviewed inventory](../04_Studies/Functional_Inventory/README.md). Do not treat the [superseded draft](../../old/baseline-e058b9c/Docs/CLIENT_REQUIREMENTS.md) as approved requirements. Its FR identifiers do not identify paragraphs of the final brief.

For each need record a stable ID, source section and item, inventory reference, actor, observable outcome, independently checkable criteria, status and unresolved dependencies. Separate Functional, Quality and Constraints records when populated. No invented measurements. Record decisions excluded, superseded or deferred with rationale. Check both directions including requirements absent from the short brief. G1.4 adds use case links; G1.5 traces general behavior to these cases and requirements; later gates add design and verification evidence.

| Inventory domain | Source for extraction | Coverage status |
| --- | --- | --- |
| U01 Conversations | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/CONVERSATIONS.md) | [60 records](Functional/U01_Conversations.md) · approved |
| U02 Projects | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/PROJECTS.md) | [25 records](Functional/U02_Projects.md) · approved |
| U03 Profiles | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/PROFILES.md) | [19 records](Functional/U03_Profiles.md) · approved |
| U04 Providers | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/PROVIDERS.md) | [33 records](Functional/U04_Providers.md) · approved |
| U05 Instructions | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INSTRUCTIONS.md) | [15 records](Functional/U05_Instructions.md) · approved |
| U06 Context and memory | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/CONTEXT_AND_MEMORY.md) | [31 records](Functional/U06_Context_and_memory.md) · approved |
| U07 Tools and skills | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/TOOLS_AND_SKILLS.md) | [56 records](Functional/U07_Tools_and_skills.md) · approved |
| U08 Permissions | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/PERMISSIONS.md) | [17 records](Functional/U08_Permissions.md) · approved |
| U09 Delegation | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/DELEGATION.md) | [17 records](Functional/U09_Delegation.md) · approved |
| U10 Automation | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/AUTOMATION.md) | [10 records](Functional/U10_Automation.md) · approved |
| U11 Extensions | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) | [6 records](Functional/U11_Extensions.md) · approved |
| U12 Supervision | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) | [7 records](Functional/U12_Supervision.md) · approved |
| U13 Settings | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) | [9 records](Functional/U13_Settings.md) · approved |
| U14 Interface | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) | [8 records](Functional/U14_Interface.md) · approved |
| U15 Data | [Decision evidence](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) | [6 records](Functional/U15_Data.md) · approved |

## Cross-domain records

- [Constraints](Constraints/CONSTRAINTS.md) · [Quality objectives](Quality/QUALITY.md) · [G1.1 evidence](../../old/baseline-e058b9c/Docs/G1/EXTERNAL_CONSTRAINTS.md)
- [Final inventory decisions](../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md): R01–02 → U08, R03 and R11 → U09, R04 and R10 → U10, R05 and R08–09 → U15, R06 → U13, R07 → U11. Earlier proposals do not override these decisions.
- The C numbers refer to the English brief at `98de854`, not a numbering scheme for future translations. Each domain file gives the inverse lookup. A client item can have several records and cross-domain checks; count it once. These references demonstrate linkage, not verified behavior or exhaustive semantic coverage.

## Review handoff to G1.4

G1.3-B: all nine product quality directions were approved. The [quality register](Quality/QUALITY.md) separates agreed objectives from proposed checks. Quantitative performance targets await G3 evidence. G1.3-C reconciles cross-domain boundaries; G1.3-D reviews the register as a whole. Neither step is a product test or G1 closure.

G1.3-C/R01–R04: see FR-U09-005 for protection of the pilot conversation. **R05 deferred, not approved:** G1.4 should expose the case of suspension during an unavailable model. G1.5 defines general delegation rules. Detailed settings changes and resumption conditions belong to SFD after G3. No new permission to change frozen settings follows from suspension.

1. Check individual effects in compound rows. Review inventory-only refinements and linked operations against the original decisions. Do not equate equal headings with coverage.
2. Separate replay from branching (C31), compare direct and Kanban permissions and recovery, and distinguish operating-system rights from agent mode for scheduled scripts. Review credit consent separately from entitlement display.
3. Carry open thresholds, effective isolation, actual model capabilities and cost evidence forward. Do not treat them as verified safeguards. The user approved the register, not implementation.

## Client to functional records

**Direct** means the capability expresses at least part of the client item. Its acceptance details still come from inventory. **Refinement** is a supporting rule, exception or additional safeguard, not explicitly requested by that item. A dash in C denotes inventory-only scope. The classification supports review; refinements are not additional client requests. Repeated links are not additional obligations.

For shared checks reuse the owner’s evidence: U01 composer → U14 presentation, U03 deletion → U10 schedules, U09 mission blocking → U01 lifecycle, U01 note deletion → U15 retention. Evaluate lettered outcomes independently under the same ID. Do not equate one link with full satisfaction.

| C | Client need | Direct | Refinement |
| --- | --- | --- | --- |
| 15 | Start a standalone conversation or link it to an existing project. | FR-U01-001, FR-U01-002 | — |
| 16 | Attach documents, images or text excerpts and identify the files I want the assistant to work on. | FR-U01-012, FR-U01-018, FR-U01-019 | FR-U01-011, FR-U01-013, FR-U01-015, FR-U01-016, FR-U14-005 |
| 17 | Ask a follow-up question, correct a request already in progress or queue an instruction for later. | FR-U01-029, FR-U01-032 | FR-U01-030, FR-U01-031, FR-U01-035, FR-U01-036, FR-U01-037, FR-U04-014, FR-U04-015, FR-U04-016, FR-U04-030, FR-U04-031 |
| 18 | View and retrieve documents produced during the conversation. | FR-U01-014 | — |
| 22 | Keep each project’s conversations, folders and working instructions together. | FR-U02-001 | FR-U02-002, FR-U02-003, FR-U02-007, FR-U02-008, FR-U02-009 |
| 23 | Run several independent conversations about the same project with different assistants. | FR-U01-003 | FR-U01-004, FR-U01-005 |
| 24 | Link, move or detach a conversation without moving my files. | FR-U01-007 | FR-U01-006, FR-U01-008, FR-U02-006, FR-U07-045 |
| 25 | Hide a project or remove it from the application without deleting its contents. | FR-U02-015, FR-U02-017, FR-U02-024 | FR-U02-016 |
| 29 | Name, organize, search and filter conversations, including archived ones. | FR-U01-009, FR-U01-045, FR-U01-047, FR-U01-048 | FR-U01-046 |
| 30 | Keep my drafts when switching between conversations. | FR-U01-017 | — |
| 31 | Return to an earlier request or explore a different approach while preserving the original conversation. | FR-U01-043 | FR-U01-041, FR-U01-042, FR-U01-044, FR-U06-018, FR-U07-047, FR-U07-048, FR-U08-015 |
| 32 | Archive, restore, export or delete a conversation. | FR-U01-052, FR-U01-053, FR-U01-055, FR-U01-059, FR-U15-006 | FR-U01-054, FR-U01-056, FR-U01-057, FR-U01-058, FR-U01-060, FR-U02-018, FR-U07-049, FR-U15-004 |
| 40 | Start with a general-purpose assistant that is ready to use. | FR-U03-007 | FR-U03-008 |
| 41 | Create, customize and duplicate specialist assistants for tasks such as writing, software development or review. | FR-U03-004, FR-U03-005 | FR-U03-001, FR-U03-002, FR-U03-003 |
| 42 | Choose each assistant’s tools, skills and responsibilities. | FR-U03-005, FR-U03-016, FR-U05-001, FR-U07-036 | FR-U07-037 |
| 43 | Set a preferred assistant for everyday conversations or for a particular project. | FR-U02-012, FR-U03-009, FR-U13-001 | FR-U03-014, FR-U13-002 |
| 47 | Use models on my computer or through online services, including my ChatGPT subscription. | FR-U04-001, FR-U04-003, FR-U04-005, FR-U04-022 | FR-U04-002, FR-U04-023, FR-U04-024, FR-U04-025 |
| 48 | Choose a model suited to the assignment and adjust its reasoning effort when that option is available. | FR-U01-022, FR-U04-005, FR-U04-008 | FR-U04-007, FR-U04-012, FR-U04-013, FR-U04-026, FR-U04-027, FR-U04-028, FR-U04-029, FR-U04-033 |
| 49 | Switch models during an assignment and decide what information to share with the new service. | FR-U04-009 | FR-U04-010, FR-U04-011, FR-U06-021, FR-U07-046 |
| 53 | Set general instructions and rules for a particular assistant or project, and see which instructions actually apply. | FR-U02-014, FR-U05-001, FR-U05-010 | FR-U02-013, FR-U05-002, FR-U05-003, FR-U05-004, FR-U05-005, FR-U05-006, FR-U05-007, FR-U05-009, FR-U05-012, FR-U05-013, FR-U05-014 |
| 54 | Choose what my assistants can remember between conversations. Review, correct or delete their notes. | FR-U06-011, FR-U06-012, FR-U06-014, FR-U06-016, FR-U06-020 | FR-U03-006, FR-U06-013, FR-U06-015, FR-U06-017, FR-U06-018, FR-U06-019, FR-U06-022, FR-U06-023, FR-U06-024, FR-U06-025 |
| 55 | Continue long conversations without losing important decisions or access to the original exchanges. | FR-U06-007, FR-U06-028 | FR-U01-023, FR-U03-012, FR-U03-018, FR-U03-019, FR-U06-001, FR-U06-004, FR-U06-005, FR-U06-006, FR-U06-008, FR-U06-026, FR-U06-027, FR-U06-029 |
| 56 | Make a fresh start without erasing the conversation history, or prepare a summary to hand the work over. | FR-U01-038, FR-U06-010 | FR-U01-023, FR-U01-039, FR-U03-011, FR-U06-031, FR-U07-044, FR-U14-004 |
| 64 | Find, read, compare, organize and edit files or folders, individually or in batches. | FR-U07-001, FR-U07-002, FR-U07-004, FR-U07-005 | FR-U07-006, FR-U07-007, FR-U13-008 |
| 65 | Extract information from documents, images and PDF files. | FR-U07-021 | — |
| 66 | Combine and analyze tables, data files and databases, including large datasets. | FR-U07-019, FR-U07-020, FR-U07-052 | FR-U07-051, FR-U07-053 |
| 67 | Produce reports, spreadsheets, charts, presentations and editable documents. | FR-U07-022 | FR-U07-023 |
| 71 | Search the web, compare findings and trace them back to their sources. | FR-U07-024 | — |
| 72 | Browse websites, fill in forms and let me take over whenever my input is needed. | FR-U07-025, FR-U07-026 | — |
| 73 | Exchange files and data with services I authorize. | FR-U07-028, FR-U07-029 | FR-U07-055, FR-U08-007 |
| 77 | Explore a project, understand how it works and make changes to its code. | FR-U07-003, FR-U07-004 | — |
| 78 | Run commands, scripts and tests with my existing tools, then review the results. | FR-U07-012, FR-U07-013 | — |
| 79 | Start, monitor and stop programs needed for an assignment. | FR-U07-015 | FR-U07-016, FR-U07-017, FR-U07-018 |
| 80 | Review file changes and work with the version history of my projects. | FR-U02-020, FR-U07-010, FR-U07-011 | FR-U02-019, FR-U02-021, FR-U02-025, FR-U14-006 |
| 88 | Develop a plan with the assistant and approve it before work begins. | FR-U07-040 | — |
| 89 | Set a goal that stays visible throughout the conversation, change it or put it on hold. | FR-U07-041, FR-U07-042 | — |
| 90 | Track current and completed steps, reorder priorities or remove a step that is no longer needed. | FR-U07-038, FR-U07-039 | — |
| 91 | Stop work or redirect it without waiting for it to finish. | FR-U01-032, FR-U01-033, FR-U07-043 | FR-U01-034, FR-U04-019, FR-U07-056 |
| 95 | Delegate research or checks in parallel without managing each conversation separately. | FR-U09-001, FR-U09-002 | FR-U08-010, FR-U09-003, FR-U09-015 |
| 96 | Choose a specialist myself or let the lead assistant select a suitable one. | FR-U09-004 | FR-U05-009, FR-U08-011, FR-U09-005, FR-U09-007, FR-U09-015, FR-U09-016, FR-U09-017 |
| 97 | Organize a complex assignment into tasks, see how they depend on each other and distribute the work among several assistants. | FR-U09-009, FR-U09-012, FR-U09-013 | FR-U04-020, FR-U09-010, FR-U09-015 |
| 98 | Review contributions, request corrections and decide which steps require my personal approval. | FR-U09-006, FR-U09-011 | — |
| 102 | Schedule a one-off or recurring task using an assistant or running one of my scripts directly. | FR-U10-001, FR-U10-002, FR-U10-003 | FR-U10-009 |
| 103 | Manage automations independently of projects: edit them, pause them or run them on demand. | FR-U10-001, FR-U10-004 | FR-U03-015, FR-U10-008 |
| 104 | Review results and missed runs. Receive an alert when a task fails or a decision is needed. | FR-U10-005, FR-U10-006, FR-U10-010 | — |
| 112 | Adjust how independently my assistants can act to suit the sensitivity of the work. | FR-U03-009, FR-U08-001 | FR-U05-008, FR-U08-014 |
| 113 | Choose which files, folders and services they can access, distinguishing permission to view from permission to edit. | FR-U02-004, FR-U02-005 | FR-U02-010, FR-U02-022, FR-U02-023, FR-U08-002, FR-U08-006, FR-U08-008 |
| 114 | Understand the consequences of an action before approving it once or for the conversation. Be able to withdraw that approval. | FR-U08-003, FR-U08-004, FR-U08-012 | FR-U05-008, FR-U08-005, FR-U08-006, FR-U08-013, FR-U08-014, FR-U08-015, FR-U08-016, FR-U08-017 |
| 115 | Run selected tasks in an isolated environment and keep my personal browsing sessions private. | FR-U07-014, FR-U08-009 | FR-U07-027, FR-U13-009 |
| 119 | Spot conversations that need my attention and understand what is blocking progress. | FR-U12-002 | FR-U04-020, FR-U04-021, FR-U12-001 |
| 120 | Review actions taken, files changed and results obtained, including when only part of the work succeeded. | FR-U05-010, FR-U06-002, FR-U12-004 | FR-U05-011, FR-U05-015, FR-U06-003, FR-U06-030, FR-U07-008, FR-U07-009, FR-U07-037, FR-U12-003 |
| 121 | Track usage, quotas and spending by conversation, model or provider when the information is available. | FR-U04-006, FR-U12-005 | FR-U06-001, FR-U06-027 |
| 122 | Use my existing subscriptions first and decide whether to spend extra credits. | FR-U04-001, FR-U04-006, FR-U04-032 | FR-U04-017 |
| 126 | Find reports and deliverables from completed assignments. | FR-U09-002, FR-U09-012, FR-U15-005 | FR-U09-008 |
| 127 | Choose what to include in a readable export of a conversation. | FR-U15-006 | — |
| 128 | See how much storage is in use, select data for cleanup and preview what will be deleted. | FR-U15-001, FR-U15-002 | FR-U15-003 |
| 129 | Keep my working files when deleting a conversation. | FR-U01-055 | FR-U01-057, FR-U01-060, FR-U15-003, FR-U15-004 |
| 137 | Switch easily between conversations and access assistant settings from the current conversation. | FR-U01-022, FR-U14-001, FR-U14-003 | FR-U01-040, FR-U14-004 |
| 138 | View or edit a text file alongside a conversation, compare changes and keep the plan within reach. | FR-U14-002 | — |
| 139 | Adjust the screen layout, appearance, sounds and notifications and retain my preferences. | FR-U13-003, FR-U14-007, FR-U14-008 | — |
| 143 | Turn a proven working method into a reusable skill and choose which assistants can use it. | FR-U07-031 | FR-U07-033 |
| 144 | Create, import, adapt and share skills without losing the originals. | FR-U07-031, FR-U07-032, FR-U07-034 | FR-U03-017, FR-U07-035, FR-U07-054 |
| 145 | Add or replace tools, services and interface features using my own extensions or those provided by others. | FR-U11-001, FR-U11-002 | FR-U11-003, FR-U11-004 |
| 146 | See what access an extension requests and which assistants it affects. Disable it and restore the original feature. | FR-U11-005, FR-U11-006 | — |
| 150 | Find a setting, distinguish my choices from default values and reset part of the configuration. | FR-U13-004 | FR-U13-005, FR-U13-007 |
| 151 | Test connections and identify settings that prevent an assistant or service from working properly. | FR-U12-006 | FR-U04-004, FR-U04-018 |
| 152 | Share a diagnostic report without revealing my credentials. | FR-U12-007 | — |
| 153 | Receive application update notifications and choose when to install updates. | FR-U13-006 | — |
| 163 | I want to close the window without interrupting an assignment. If I quit the application entirely, all activity must stop. When I return, I want to identify interrupted work and decide what to resume. | FR-U06-009, FR-U07-050, FR-U10-007 | FR-U09-014 |
| — | Inventory only | — | FR-U01-010, FR-U01-020, FR-U01-021, FR-U01-024, FR-U01-025, FR-U01-026, FR-U01-027, FR-U01-028, FR-U01-049, FR-U01-050, FR-U01-051, FR-U02-011, FR-U03-010, FR-U03-013, FR-U07-030 |
