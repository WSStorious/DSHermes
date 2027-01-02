# G1.3 · U10 — Automation

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/AUTOMATION.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Scheduling

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U10-001 | Create independent tasks | Create from chat and from the automation panel. Selecting a working directory never links the schedule to a project. | 102,103 | 3 |
| FR-U10-002 | Choose a schedule | Check a single date and time separately from recurring intervals. | 102 | 7 |
| FR-U10-003 | Select execution type | Choose a specific agent profile or run a command or script without a model. | 102 | 8 |
| FR-U10-004 | Manage a task | Verify editing, pausing, reactivation, immediate launch and deletion separately. | 103 | 9 |
| FR-U10-005 | Inspect scheduled work | Review the next execution and each past run’s results, deliverables and errors. | 104 | 10 |
| FR-U10-006 | Receive intervention alerts | Failure produces an alert. An agent needing approval waits and notifies the user. | 104 | 11,19 |
| FR-U10-007 | Keep schedules independent of the window | Scheduled work can run with the window closed, not after explicit quit. No automatic restart of interrupted execution. | 163 | 17 |
| FR-U10-008 | Handle profile removal | For retained configurations after FR-U03-015: (a) disable affected schedules, (b) require explicit reassignment before reactivation, (c) never substitute Default or a namesake. | 103 | 18 |
| FR-U10-009 | Run a model-free script | Use executing account rights without an agent permission mode. Choosing a directory adds no rights. | 102 | 19 |
| FR-U10-010 | Review missed schedules | Missed runs appear in history after restart. Launch manually without automatic replay. | 104 | 20 |

## Reverse index — client to register

| C | Client item | U10 suffixes |
| --- | --- | --- |
| 102 | Schedule a one-off or recurring task using an assistant or running one of my scripts directly. | 001, 002, 003, 009 |
| 103 | Manage automations independently of projects: edit them, pause them or run them on demand. | 001, 004, 008 |
| 104 | Review results and missed runs. Receive an alert when a task fails or a decision is needed. | 005, 006, 010 |
| 163 | I want to close the window without interrupting an assignment. If I quit the application entirely, all activity must stop. When I return, I want to identify interrupted work and decide what to resume. | 007 |

## Boundaries for reconciliation

R04 and R10 apply. No project linkage, event triggers, reminder-only tasks, scheduled Kanban launches or mandatory success alerts. No external wake-up.
