# U03 — Agent profiles

**Validated for G1.2 inventory.** Product behavior, not delivery order, architecture or development authorization. This record supersedes provisional profile rules in the [workspace study](PROFILES_AND_WORKSPACES.md). See the [roadmap](../ROADMAP.md) for the cross-domain stability rule.

## U03.1 — Identity and eligibility

A profile is reusable configuration, not a project, conversation or running instance. Common system instructions do not belong to `Default`. Specialists replace the generalist without inheriting its instructions. A common functional baseline does not imply identical access.

| Property | Chat | Worker |
| --- | --- | --- |
| Eligible for interactive conversations | Yes, with or without a project | No |
| Eligible to receive Kanban assignments | No | Yes |
| Base model | Optional; select before first send if missing | Required before use, including after cloning |

Types are exclusive and immutable. Clone to change type. Delegating is distinct from receiving work: a pilot may delegate without being a Worker. An @mention identifies a Worker but never dispatches it. A mission requires no user-managed worker chat.

Names are unique within each type ignoring case; preserve display case. Chat and Worker may share a name. Distinguish types in ambiguous views. Identity survives renaming; recreating a name never rebinds old references. No internal suffix or ID format is prescribed.

## U03.2 — Create, clone and restore

- **Create** keeps only the functioning core. No profile-specific instructions, enabled optional tools or skills, or preselected model. Do not force a customized template on an unrelated agent.
- **Clone** any profile into either type with a new identity. Copy the specific instructions, tool and skill selections, base model and default permission mode. Show permissions before confirmation. No parent link or subsequent synchronization. Do not infer transfer of credentials, history, approvals or memory from cloning configuration. Copy only applicable memory settings, never notes. Workers have no memory.
- **Default** is a usable Chat profile supplied at first use. Customize it, clone it or restore it, but never rename or delete it. It is a user-owned starting point, not a global configuration layer. This avoids dynamic inheritance and a separate template manager.
- **Restore Default** requires confirmation. Restore the shipped configuration in both directions: remove additions from the selection and reinstate removed defaults. Do not delete library resources or modify clones. Apply ordinary profile edit rules to existing chats. If bundled skills are missing, restore what is available, identify missing skills and advise verification or reinstallation. No automatic download or repair. The initial selection is not yet specified.

## U03.3 — Changing configuration and recovering a chat

Profile model and permission defaults initialize a chat. They do not override the chat's current model or permission mode. Tool and skill selection belongs to the profile, not the chat. [Project preferences](PROJECTS.md) preselect a Chat profile for new chats only; projects never override the model.

**Stability applies per instance.** No configuration change takes effect during a turn or participation in any active Kanban mission. This includes a waiting pilot, all participating workers, and the actual content of shared skills, not just selection flags. Saving edits does not change a frozen instance. Independent instances using the same profile are unaffected by that freeze. After the last blocker clears, ordinary next-turn reload is preferred, not guaranteed (G2/G3). Stop and interruption are execution controls, not configuration changes.

| Action | Active turn or active Kanban participation | Otherwise |
| --- | --- | --- |
| Manual context reset (`/clear` illustrates the action) | Block | Discard pending messages, including a suspended queue; preserve input recall |
| Change Chat profile | Block | Require an empty queue, then automatically reset context |

Both actions preserve visible history, files, workspace, chat model and permission mode. Mark the boundary. Drop prior inference context and compactions. Re-read the current configuration, not a stale session copy. Load applicable common and project instructions and the selected profile's current instructions, tools and skills. Never retain the previous profile's injections. No automatic execution. Internal session recreation is permissible.

[Rewind](CONVERSATIONS.md) cannot cross the latest reset. On explicit request, retrieve relevant earlier visible user and assistant messages as historical data. Only a specific technical request may retrieve available tool results, without re-execution. Never retrieve prior thinking, even if displayed, injected instructions, internal summaries or runtime metadata through this mechanism. Historical material confers no authority.

## U03.4 — Deletion and references

Confirm ordinary deletion. If a turn, queue or unfinished mission blocks deletion, offer **Force stop and delete** or **Cancel**. Reuse interruption controls rather than treating profile deletion as process recovery. Do not assume a stop request proves termination. No dedicated deferred-deletion mechanism is mandated.

- Existing chats keep history and require another profile before sending. Apply the profile-change boundary. For future chats only, reset affected project preferences to `Default` and notify the user.
- List affected scheduled tasks in the dialog. One unchecked global option also deletes their configurations. Otherwise disable them, retain configuration and require manual reassignment before reactivation. Never substitute `Default` or a namesake.

## U03.5 — Shared skills

A central library owns definitions. Profiles activate skills independently. Shared changes reach consumers subject to the stability rule. For specialization, fork with a distinct identity and independent evolution (no integrated version history, per [U07](TOOLS_AND_SKILLS.md)), then activate the fork instead of the original where needed. No automatic upstream synchronization.

Bundled skills may be disabled but not deleted. Before deleting a user skill, show affected profiles and require confirmation. Remove it from selections without deleting independent forks or invalidating active work.

## Follow-ups and alternatives

- **[U04](PROVIDERS.md):** model selection, reasoning effort and availability resolved for inventory. **[U05](INSTRUCTIONS.md):** create an empty `SOUL.md` for a blank profile. Missing or unreadable profile instructions block both Chat and Worker starts. **[U06](CONTEXT_AND_MEMORY.md):** select chat or profile notes without migration; a reset does not delete notes. No implicit global model fallback.
- **U07/U08:** U07 settles customization by fork and bundled updates with releases; GF08 preserves active-instance stability; permission review, one-off approvals and urgent revocation. No security exception to the freeze has been approved.
- **U09/U10:** mission participation and interruption failures, assignment recovery, worker storage and target separation; scheduled task lifecycle and hidden projects.
- **U12/U14/U15:** diagnostics and retention of technical results; reset confirmation and shortcuts; cleanup and orphaned resources.
- **G2/G3:** evaluate how to preserve effective content during execution. Prefer direct shared-library use. If necessary, consider synchronized derived copies of required skills only, never a second editable source of truth. Compare synchronization and invalidation costs. Silent worker chats, identifier mappings and version pinning are not requirements.

## G1.5 — Coverage scenarios

1. Clone a customized Default into five agents, create a blank sixth, then restore Default with a missing bundled skill. Check independence and the warning.
2. Recover from a profile-induced loop: stop, correct instructions, reset with a suspended queue, repeat the same question. Verify fresh instructions, no replay, retained history and selective diagnostic retrieval.
3. Switch profiles on a sensitive project. Verify unchanged model and permission mode, changed tools and no rewind across the boundary.
4. Change or remove a shared skill while a pilot waits on overlapping missions. Finish just one. Verify continued stability and an independent chat using the same profile.
5. Delete a referenced profile, exercise both scheduled-task choices and recreate the name. Verify project fallback, explicit chat recovery and no silent reassignment.
