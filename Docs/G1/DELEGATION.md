# U09 — Delegation and orchestration

**G1.2 · Validated functional inventory.** A user can delegate from a project or a standalone chat in all three modes. No separate Worker chat or reusable team configuration is required. The user can select specialists case by case. See [profiles](PROFILES.md), [permissions](PERMISSIONS.md) and [individual planning](TOOLS_AND_SKILLS.md). A TODO is not a Kanban board.

## U09.1 — Subagents

- A01–04: the pilot can delegate a one-off task, run multiple subagents in parallel, continue working and follow progress.
- A07 and A09: the pilot receives conclusions and available deliverables. Allow a model choice independent of the pilot. This is not a mission-level override of a Worker profile's model under [U04](PROVIDERS.md).
- A08 and A10: each intervention is independent. No reuse of a finished subagent for follow-up and no nested subagent delegation. A05–06 (mid-task instructions and individual interruption controls) were not selected as separate features.

## U09.2–6 — Specialists outside Kanban

The user may designate the target profile or let the pilot choose. Only **one specialized mission at a time per conversation** outside Kanban, across profiles. This does not limit parallel subagents. The pilot can work on other tasks and the user can keep talking to the pilot meanwhile.

Wait for completion or explicitly stop delegated work before archiving, deleting or moving its conversation, including between pilot turns. Never use delegation to circumvent refusal. Pass explicit prohibitions to all relevant participants.

The pilot waits for the report before exchanging further information with that specialist. Questions come back with the report. The pilot may then ask the same specialist to continue that mission using the previous work. This is distinct from live steering.

When another specialist takes over, the pilot opens a new mission and forwards useful findings and deliverables. Do not transfer a live assignment. After runtime shutdown, an interrupted direct assignment also requires a new mission, not automatic or in-place resumption. This does not discard the pilot's chat history.

No direct messaging between ordinary conversations. Specialists communicate through the pilot, not directly with each other. No saved reusable teams. The pilot transmits the user's mandate and constraints; subagents use the main agent's permissions and separate profiles use their own. Workers have context but no profile memory under [U06](CONTEXT_AND_MEMORY.md).

## U09.7–8 — Kanban

- The user and pilot create and organize cards for **one mission**. The board is not a collection of unrelated missions. Independent steps of that mission may run concurrently, even with the same profile when enough Workers are available.
- The pilot can send additional information by commenting on an active card before delivery. This is specific to Kanban. No direct specialist-to-specialist channel is needed.
- The pilot can accept a delivery or request corrections. The user can reserve selected decisions. Finishing work is not acceptance; dependent cards wait for the applicable validation.
- Users can inspect card state, dependencies, reports and deliverables; pause or resume a mission, stop an active card and reassign a card. After runtime shutdown, resume on request from recorded progress, never automatically. Preserve [U04](PROVIDERS.md) quota handling for dependent and independent work.
- Dedicated intervention history, a separate blockers view and a separate user correction control were not selected. This does not remove existing notifications or user-reserved reviews.

## Results and coverage

A Worker can deliver a file without modifying the pilot's project. The [workspace study](PROFILES_AND_WORKSPACES.md) retains alternatives, not storage or integration decisions. Preserve the difference between the working area, authorized target and returned deliverable. Leave detailed lifecycle and storage design to later stages; U15 covers retention.

For [G1.3](USE_CASES/README.md), trace a projectless task returning a script; contrast two parallel subagents with one specialist followed by another; compare a follow-up after a report with a live Kanban comment; resume a board after shutdown and verify a user-reserved validation still gates dependent work.
