# DSHermes — Client functional requirements

**Draft for client review · G1 · Inventory baseline `50e7b8d`**

## What I need

I want to work with AI assistants on my Windows computer, from a quick question to a project lasting months. I want to leave work in progress, return to it and know what was done, what remains and which decisions are mine. I should not have to supervise every action, repeat my instructions in every conversation or reconstruct the work from technical logs.

I want to use my own files, tools and model access. Choosing an assistant should not lock me into a provider. I need to know when data may leave my computer, when an action may cost extra and when the assistant cannot verify its result.

**A representative outcome:** I ask for an analysis of local records, agree on a plan, assign an independent check and leave the window closed. When I return, I can see what needs my attention, inspect the evidence, request a correction and keep the final report. I can do this without creating a software project or granting unrestricted access.

## How to read this document

The primary actor is the individual user speaking below. Assistants act on my behalf. External services and local tools may limit what they can do. Each row states a need and an example of what I would observe to accept it. Examples are not the only permitted workflows. IDs are stable; source codes link to the decision register below. The target is the finished product, not a first release or a claim that the capabilities already work.

## 1. Start work and find it again

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-001 | Work on Windows without setting up a separate Linux environment or creating a project. | I open a chat, select an available model and receive a reply. Two unrelated chats can each produce a file with the same name without overwriting each other. | G1.1, U01, U02 |
| FR-002 | Organize independent conversations around existing folders. | I can attach several chats to one folder, rename the project without renaming the folder and use it with or without Git. | U01, U02 |
| FR-003 | Find past work without losing a draft. | I switch chats in the sidebar, search titles, filter by project or tags, reopen an archived chat and return to my unsent text and attachments while the application is running. | U01, U14 |
| FR-004 | Change where I work without moving my files by accident. | Moving a chat preserves its history, changes the applicable working area and leaves the original files in place. If a folder disappears, I can still read the history and choose how to reconnect. | U02, U07, U08 |
| FR-005 | Remove an organizational link without destroying work. | I can hide a project and show it again. Removing it never deletes project files; restoring a previously archived chat does not silently reconnect it to a recreated project. | U02 |
| FR-006 | Provide relevant material directly in a conversation. | I can quote a passage, refer to a file, drop an attachment or edit a collapsed long paste. An unsupported attachment is identified before sending; my model is not silently replaced. | U01, U14 |

## 2. Choose who assists me and what they know

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-007 | Start with a useful general assistant and create specialists. | I can customize, restore or independently copy Default. I can create a conversational assistant or a delegated worker with its own instructions, model, tools and skills. | U03, U07 |
| FR-008 | Know which assistant will answer before I send. | A new chat uses the configured project preference, otherwise my personal preference, otherwise Default. Switching an existing chat to a project does not silently replace its assistant. | U02, U03, U13 |
| FR-009 | Separate general working rules, specialist responsibilities and project conventions. | I can inspect the instructions actually supplied. A file in an additional folder does not override project rules. An unavailable required profile instruction is reported rather than silently ignored. | U05, U12 |
| FR-010 | Keep an active assignment stable while preparing future changes. | Editing shared instructions or a skill does not change the work already under way. I can still interrupt work and revoke additional access. | U03, U05, U07, U08 |
| FR-011 | Decide whether an assistant keeps notes and who can use them. | I can disable memory, choose notes specific to a conversation or shared by a profile, inspect and edit them. Switching does not merge them. Workers do not gain access to profile memory. | U03, U06 |
| FR-012 | Prevent a suggestion from becoming a lasting preference without my agreement. | I can see the exact proposed addition to persistent notes and decline it. An assistant's individual note is traceable and never grants authority. | U05, U06 |
| FR-013 | Start fresh without losing the record of previous work. | I confirm a context reset. Earlier exchanges remain readable but are not automatically reused. I can explicitly retrieve selected information without repeating an operation. | U01, U03, U06, U14 |

## 3. Choose models and control cost

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-014 | Use a local model without a cloud account and configure other connections. | I can save an offline connection, test it later and distinguish identical model names served by different connections. | G1.1, U04, U12 |
| FR-015 | Use my included ChatGPT allowance rather than silently incur separate charges. | I can distinguish subscription use from paid alternatives. Additional credits require my prior permission. Unknown balances are not displayed as zero or unlimited. | G1.1, U04, U12 |
| FR-016 | Choose the model and supported reasoning effort for a chat. | I can find or hide models, see my effective selection and change it without changing unrelated conversations. A missing model is reported, not silently substituted. | U03, U04, U14 |
| FR-017 | Decide whether to send earlier work to a different source. | Before switching sources I can retain context, reset or cancel. If the new model cannot fit the context I see a warning and can choose a remedy. | U04, U06 |
| FR-018 | Continue long assignments without losing their history. | I can distinguish current context use from total consumption, inspect what was sent and request compaction. Automatic compaction leaves history readable; failure does not silently erase context. | U06, U12 |
| FR-019 | Recover from a provider interruption without duplicating work. | Pending messages wait for my decision. I can retry, skip or clear the queue. Restored connectivity alone does not resend a request whose outcome is uncertain. | U01, U04 |

## 4. Direct the work without supervising every step

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-020 | Distinguish a follow-up from an immediate correction. | I can edit or remove a queued message, or steer the current turn. Stop interrupts the turn, clears the queue and leaves the partial response identifiable. | U01 |
| FR-021 | See progress and adjust priorities. | I can reorder or remove a TODO step. The assistant adapts the work or explains a dependency conflict. I can discuss new or rewritten steps in the chat. | U07, U14 |
| FR-022 | Agree on a plan before carrying it out. | I can revise the plan with the assistant, approve it and review material changes. Approval does not confer additional access. | U07, U08 |
| FR-023 | Keep an objective visible across turns without losing control. | I can adjust, suspend, resume or abandon a Goal. When combined with a Plan, the Goal is its final step. A detour does not silently mark it achieved. | U07 |
| FR-024 | Return to an earlier question without losing unrelated work. | Rewind reruns the question against current files, retaining valid earlier intermediate work. It does not roll back external changes or authorize repeating them. | U01, U07, U08 |
| FR-025 | Explore another direction while retaining the original conversation. | I can branch at a selected point or duplicate the conversation without replaying work, sharing live processes or copying single-use approvals. | U01, U06, U07, U08 |
| FR-026 | Close the window without cancelling useful work. | Work continues with the window closed. Explicit quit stops execution and scheduling. After restart I see interrupted work as such and decide whether to resume after checking prior effects. | G1.1, U06, U07, U09, U10 |

## 5. Control access and review consequences

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-027 | Choose between workspace writing, automatic risk assessment and full access. | I can see the active mode. Changing profile preserves the chat mode, even Full Access, but clears additional chat grants. Full Access does not override my instructions or system rights. | U03, U08, U14 |
| FR-028 | Extend access without giving blanket permission. | I can add a read-only or writable folder. For a requested action I see the target and consequences, and can authorize once, authorize for this chat or refuse. Silence is not approval. | U02, U08 |
| FR-029 | Inspect and withdraw existing grants. | Reset retains chat grants but not one-off approvals. After revocation new actions cannot rely on the withdrawn grant. A running operation may finish. | U05, U08 |
| FR-030 | Protect my accounts and personal browsing sessions. | I can configure service credentials or sign in manually. The assistant uses a dedicated browser, not my personal sessions. Authentication alone does not authorize publication. | U07, U08 |
| FR-031 | Choose an isolated working environment without abandoning one I already use. | I can identify the supplied option or select my own configured alternative and see the protection actually available. Missing isolation is never silently replaced by unrestricted execution. | U07, U08 |
| FR-032 | Know what changed and what failed. | After a partial edit I see completed and failed actions, can inspect per-file differences without Git and am not told unrelated changes were made by the assistant. | U02, U07, U12 |

## 6. Get usable results from my tools and information

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-033 | Find and understand relevant files and code. | I can request filtered searches, excerpts and references. Incomplete searches are identified and text matches are distinguished from verified symbol relationships. | U07 |
| FR-034 | Prepare and change files and folders. | I can request edits across files, copies, moves, comparisons, archives and integrity checks. I can inspect changes and request a check for intervening edits. | U07 |
| FR-035 | Run existing commands, scripts and services. | I can have the assistant inspect output, provide input, check status or stop a process. Useful services can span turns; obsolete processes are cleaned up and failed shutdowns are reported. | U07 |
| FR-036 | Analyse more data than fits in a chat. | The assistant can filter, join and aggregate structured files or relational data, keep useful intermediate results and deliver a report. SQLite is included; other database environments can be supplied by me. | U07 |
| FR-037 | Produce documents I can use outside the conversation. | I can obtain editable documents, spreadsheets, charts, presentations and PDFs, extract text from images and preview or retrieve delivered files. | U01, U07 |
| FR-038 | Research and interact with online resources. | I can obtain sourced findings, interact with dynamic pages, take over the dedicated browser, use authorized services and verify file transfers. A pasted URL alone does not initiate a visit. | U01, U07, U08 |
| FR-039 | Work with versioned files without confusing repository and project boundaries. | I can view the branch and local differences for a project subfolder. Before using commit, push or pull controls I can distinguish the actual scope from the filtered view. | U02, U07, U14 |
| FR-040 | Reuse a working method without altering the supplied original. | I can import, inspect, copy, adapt, export and assign skills. An assistant can suggest an improvement but cannot change the library on its own initiative. | U03, U07 |
| FR-041 | Adapt the product to my existing tools. | I can install local or Git extensions, use local or remote MCP services and inspect permissions and affected profiles. Disabling a replacement restores the original feature and settings. | U07, U08, U11 |

## 7. Delegate and automate

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-042 | Ask for parallel contributions without managing extra conversations. | The pilot can use several independent subagents with its own permissions and collect their findings while continuing work. | U08, U09 |
| FR-043 | Give a specialist a task and ask for corrections. | One direct specialist assignment can run per chat outside Kanban. I can continue talking to the pilot and request follow-up after the report. The specialist uses its own rights, not delegation to evade a refusal. | U08, U09 |
| FR-044 | Organize one complex mission around dependent tasks. | I can inspect cards, pause, reassign or resume work. Independent cards can proceed in parallel; dependent work waits for required review, including decisions I reserve. | U04, U09 |
| FR-045 | Keep control when returning to a delegated assignment. | I must finish or explicitly stop delegated work before moving, archiving or deleting the chat. After shutdown I can resume a Kanban mission explicitly; an interrupted direct assignment requires a new mission. | U01, U09 |
| FR-046 | Schedule work independently of projects. | I can create a one-off or recurring task from chat or the automation panel, select a working directory, edit, pause, run on demand or delete it. | U10 |
| FR-047 | Distinguish automated agents from my own scripts. | An agent awaiting authorization pauses and notifies me. A script without an agent runs under the executing account's system rights, not an agent permission mode. | U08, U10 |
| FR-048 | Understand what happened while I was away. | I can inspect run history, failures and deliverables. Missed schedules appear after restart and I can launch them manually without automatic replay. | G1.1, U10, U12 |

## 8. Inspect, maintain and retain my work

| ID | I need to… | I can verify this when… | Source |
| --- | --- | --- | --- |
| FR-049 | Spot a blocked conversation and understand why. | I see an indicator beside its name, can expand calls, inspect errors, retries and actual configuration, test connections and export a diagnostic report with secrets removed. | U06, U12, U14 |
| FR-050 | Understand resource use over time. | I can compare reported usage, cache, costs, quota and response times by chat, provider or model and overall for a chosen period. Missing figures are identified. | U04, U12 |
| FR-051 | Adapt the workspace to my habits. | I can edit text files beside the chat, hide or resize panels, restore my layout, select a theme, configure sounds and notifications and discover slash commands. | U13, U14 |
| FR-052 | Maintain the application without guessing what changed. | I can search settings, identify overrides, reset a section and see invalid values or deferred effects. I am notified of application updates and can initiate installation. | U11, U13 |
| FR-053 | Share the right record for the purpose. | I can export a readable conversation with optional reports, calls, results and attachments, excluding secrets and internal instructions. A separate handoff summarizes usable context for continuing work. | U06, U15 |
| FR-054 | Decide what remains after deleting a chat. | I can keep or delete its individual workspace. Individual notes disappear with history; project files and profile notes remain. I can inspect the workspace before permanent deletion. | U01, U06, U15 |
| FR-055 | Reclaim storage without losing deliverables. | I can see space by category and preview manual removal of caches, diagnostics, old instruction records, tool details, completed mission work files or retained chat folders. Mission reports and deliverables remain accessible from retained chats. | U09, U12, U15 |

## Scope and evidence boundaries

- Branching, chat duplication, occasional authorized remote access and Git action controls retain their lower priority. This does not assign a release date.
- I do not require a general desktop controller, remote control of DSHermes, a remote primary workspace, a complete IDE, a marketplace, built-in backup and restore, automatic cleanup of stored records or a dedicated onboarding wizard. Voice and media production may use external integrations.
- I need visible limitations rather than promises about a model's correctness. Actual subscription eligibility and billing, local connection capabilities, context measurements and isolation guarantees need evidence. No unapproved performance threshold, default permission mode or implementation strategy is assumed.
- This client view groups related capabilities. Retain the detailed inventory, including limits and exceptions, for traceability. Resolve discrepancies with the client rather than silently dropping a need. Full use case coverage and client acceptance are pending.

## Decision register

[G1.1 External constraints](G1/EXTERNAL_CONSTRAINTS.md) · [U01 Conversations](G1/CONVERSATIONS.md) · [U02 Projects](G1/PROJECTS.md) · [U03 Profiles](G1/PROFILES.md) · [U04 Providers](G1/PROVIDERS.md) · [U05 Instructions](G1/INSTRUCTIONS.md) · [U06 Context and memory](G1/CONTEXT_AND_MEMORY.md) · [U07 Tools and skills](G1/TOOLS_AND_SKILLS.md) · [U08 Permissions](G1/PERMISSIONS.md) · [U09 Delegation](G1/DELEGATION.md) · [U10 Automation](G1/AUTOMATION.md) · [U11–U15 and review decisions R01–R11](G1/INVENTORY_U11_U15.md).

[Standards baseline](STANDARDS.md) · [Use case coverage](G1/USE_CASES/README.md)
