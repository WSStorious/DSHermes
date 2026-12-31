# U10 — Automation

**G1.2 · Validated functional inventory.** Automations belong to one dedicated panel, **not to a project**. They can be created through the panel or by conversation. Each can have a directly selected working directory. Selecting a project directory does not create project membership. Project visibility therefore does not govern automation visibility.

| Need | Included capabilities |
| --- | --- |
| Schedule | Run once at a specified date and time or at regular intervals. |
| Execute | Assign a task to a user-selected agent profile, or run a command or script without a model. |
| Manage | Edit, pause, reactivate, delete or run on demand without waiting for the next scheduled time. |
| Inspect | See the next scheduled execution, execution history, results, deliverables and errors per run. |
| Notify | Alert on failure or when user intervention is required. |

Manual launch and scheduling suffice. No internal or external event triggers, reminder-only tasks or scheduled Kanban launches. Relative delays, calendar rules, automatic profile selection, live run status and success notifications were not selected as separate requirements.

## Existing boundaries

- [G1.1](EXTERNAL_CONSTRAINTS.md): scheduled execution requires an active runtime, not an open window. Explicit quit stops execution and scheduling. No external wake-up or automatic replay of interrupted work. This is not a first-increment commitment.
- [U03](PROFILES.md): deleting a profile identifies affected tasks. Unless their configurations are also explicitly deleted, disable them and require manual reassignment before reactivation. Never silently substitute another profile.
- [U08](PERMISSIONS.md) applies to agents. An agent needing approval waits and notifies the user. A script running without an agent uses the executing account's OS permissions, not an agent mode. A directory selection grants no additional rights.
- Show missed schedules in history after restart and allow manual launch. Do not replay automatically.

## G1.3 coverage

Create a one-off agent task by conversation, then inspect it in the panel. Schedule a recurring model-free script in a chosen directory, launch it manually, inspect a failed run and pause the schedule. Check project hiding does not hide the automation. Remove the selected profile and exercise explicit reassignment.
