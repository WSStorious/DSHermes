# U02 — Projects and workspaces

**Functional inventory closed.** This describes the target product, not delivery order. See [U01](CONVERSATIONS.md) for chat behavior and the [open study](PROFILES_AND_WORKSPACES.md) for worker alternatives. No worker workspace or delegation policy is selected here.

## U02.1 — Project creation and folder scope

Select an existing local folder, with or without Git. Suggest its name as an editable display name. Renaming the project does not rename the folder. If an active project already uses that primary root, offer to open it rather than create a duplicate. Nested projects are allowed.

A project has one primary working directory. Under Workspace Write (N1), the parent can access descendants, including nested projects. Selecting a child as the root does not grant access to its parent or siblings. Scope follows the active workspace, not the profile.

Attach optional additional folders, including on other drives. Each path has an adjacent **Read Only** (default) or **Read Write** selector. These explicit grants extend file access under Workspace Write (N1), not the working directory or instruction sources. They do not grant access to the rest of the drive. A folder-level read restriction is not a global read-only agent mode.

## U02.2 — Moving chats, changing roots and losing access

| Event | Behavior |
| --- | --- |
| Move, attach or detach a chat | Block while that chat has an active turn or pending messages. Otherwise apply the destination workspace and project instructions without transferring files or accumulating grants. |
| Replace the primary folder | Block while any affected chat is running or has pending messages. Keep the additional folder list and ask the user to confirm its access levels in the change summary. |
| Primary folder unavailable | Warn, keep history readable and block new turns. Offer reconnection, replacement of the project root or detachment of the individual chat. Never switch silently. |
| Pending messages prevent recovery | Allow explicit queue clearing even without access to the root. Once no affected turn or queue remains, allow replacement or detachment. Reconnection alone must not trigger execution. |
| Additional folder unavailable | Warn, retain its configuration and continue with the available folders. |

## U02.3 — Settings and project instructions

- Offer an optional project color, not a project icon.
- An optional project profile preselects the interactive profile for new chats only. Existing and incoming chats keep their profile. If the preferred profile is deleted, notify the user and revert the project default to the generalist without changing other settings. There is no project model override: use the profile default and chat selector.
- On initial root selection or replacement, create an empty `AGENTS.md` only if absent. **Never overwrite an existing file during setup.** An unreadable file is not absent. Support deliberate editing in DSHermes. Do not initialize files in additional folders. Creating this file may produce an untracked Git entry even with Git integration disabled.
- Only `AGENTS.md` at the active primary root supplies project instructions. Do not search ancestors, switch instructions when entering subdirectories or inject additional folders' instructions. Reading a file as reference does not give it authority. Global instructions use `DSHERMES.md`. Workers do not inherit project instructions merely by working on a target.

**Reference only:** Hermes-style next-message prediction is not a requested feature. If reconsidered, assess explicit opt-in and visibility of extra inference and quota usage. This is separate from local input recall.

## U02.4 — Visibility and removal

- **Hide** is manual and purely visual. Hide the project and its chats together; allow hidden projects to be shown again. No automatic hiding or project archive. Block hiding and removal while an associated turn or queue is active.
- **Remove** is also blocked while any non-archived chat remains. The user must move, detach, delete or archive those chats. Never remove project files, `AGENTS.md` or additional folders from disk.
- Archived chats do not prevent removal. They stay archived and restore without a project, using their individual chat workspaces. Recreating a project at the same path does not reattach them. Tags help locate them.
- When restoring a chat in a hidden project, ask “This chat belongs to a hidden project. Restore it anyway?” Confirmation restores the chat without unhiding the project or changing membership.

## U02.5 — Optional Git integration

Git integration is **off by default per project**. It does not initialize or synchronize repositories. Disabling it does not prevent authorized terminal use of Git. Show [turn-grouped diffs](TOOLS_AND_SKILLS.md) for agent file edits independently of Git, with file list, added/removed line counts and per-file comparisons; these are not a repository-wide attribution mechanism.

When enabled, detect the local repository and display its name, active branch, local change indicator and access to a line diff above the composer. Compare the working tree against `HEAD`, combining staged and unstaged changes, not against a remote branch. If the primary folder is a subtree, show repository identity but limit status and diff to that subtree. No network request is needed for this view.

Commit, push and pull controls are low priority. A subtree filter on a diff does not restrict a push or pull to that subtree. Native Git worktree management is outside the product target. Do not build speculative support. Flag a concrete decision that would make later integration impossible before adopting it.

## Deferred decisions

| Domain | Follow-up |
| --- | --- |
| U03 (resolved) | Preserve history and require explicit [profile replacement](PROFILES.md) before sending. Project fallback only affects new chats. |
| [U05](INSTRUCTIONS.md) (resolved) | Naming and precedence defined; evaluate model adherence under representative conditions. |
| [U08](PERMISSIONS.md) | Additional folders extend access, never cap broader rights. No global read-only agent mode, including for Workers. |
| [U09](DELEGATION.md) | All delegation modes work without a project. A file can be returned separately. |
| [U10](AUTOMATION.md) | The automation panel is independent of projects, including hidden ones. |
| U14 | Review Git action controls and make branch-wide consequences clear. |

## G1.3 coverage scenarios

1. A reviewer rooted at `EFT/` compares `Mod_X/` and `Mod_Y/` under the parent instructions only. A chat rooted at `Mod_X/` uses only its own instructions and gains no sibling access by nesting.
2. Add a game directory on another drive. Check read-only access, explicit write access and denial outside the selected directory. Disconnect that drive without losing its settings.
3. Lose the primary root with queued messages. Verify that history stays readable, clearing the queue permits detachment and reconnection does not send anything.
4. Remove a project with archived chats, recreate it at the same path and restore an old chat. Verify independence and preservation of files.
5. Open a repository subtree with changes both inside and outside it. Check the scoped diff against `HEAD` and verify that disabling integration leaves ordinary edit diffs available.
