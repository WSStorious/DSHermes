# Functional inventory — consolidated decisions

G1.2 complete. The [English brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) expresses user goals. This synthesis preserves the boundaries needed to interpret them. Each heading links to immutable decision evidence, not a second active specification. Carry every detailed choice, exception, alternative and pending check into G1.3 review; omission from a summary is not rejection.

## [U01 — Conversations](../../../old/baseline-e058b9c/Docs/G1/CONVERSATIONS.md)

Let users start without a project, organize chats and manage drafts, attachments and quoted material. Separate immediate corrections from queued requests. Stop clears the queue; an inference failure suspends it. Reset preserves history; rewind replays a question against current files, not a rollback. Branch and duplicate are secondary. Archive is reversible; deletion is permanent. Apply U09 and U15 before disposal.

## [U02 — Projects](../../../old/baseline-e058b9c/Docs/G1/PROJECTS.md)

Use existing folders, with or without Git. Moving a chat changes scope and instructions, not file locations. Never substitute an unavailable root silently. Additional folders extend access but do not supply instructions. Distinguish hiding from removal and subtree differences from branch-wide operations. Removing a project never deletes user files.

## [U03 — Profiles](../../../old/baseline-e058b9c/Docs/G1/PROFILES.md)

Default is customizable and restorable, not a parent profile. Chat and Worker have separate roles. Clone independently. Keep effective configuration stable during active turns and Kanban participation. Profile changes reset context and additional grants but retain the chat mode. A removed profile never silently rebinds an existing chat or schedule.

## [U04 — Providers](../../../old/baseline-e058b9c/Docs/G1/PROVIDERS.md)

Distinguish subscriptions, connections and named models. Prefer included quota and require consent for extra credits. Changing source requires a context transfer decision. Surface actual failures; never infer reliable capability from a model name. Preserve suspended work, avoid duplicate requests and distinguish activity from progress. Check costs and retry assumptions with evidence.

## [U05 — Instructions](../../../old/baseline-e058b9c/Docs/G1/INSTRUCTIONS.md)

Separate common operating guidance, explicit user exceptions, global rules, profile identity and primary project conventions. Instructions cannot expand permissions. Show effective instructions; historical injections are diagnostic only. Direct approval is required for agent changes. A Worker does not inherit project rules merely by receiving a path.

## [U06 — Context and memory](../../../old/baseline-e058b9c/Docs/G1/CONTEXT_AND_MEMORY.md)

Separate visible history, request context and optional notes. Support inspection, compaction, explicit retrieval and handoff without silent loss. Individual and persistent notes do not migrate automatically. Persistent additions require approval. Workers have no profile memory. A reset does not delete notes or revive prior authority.

## [U07 — Tools and skills](../../../old/baseline-e058b9c/Docs/G1/TOOLS_AND_SKILLS.md)

Support files, code, commands, processes, structured data, databases, documents, Git, web, dedicated browsing and authorized transfers. Distinguish SQLite interoperability from internal storage. Preserve results and report partial work; clean up owned resources. Keep TODO, Plan and Goal distinct. Select tools per profile and protect skill originals. Preserve detailed operation lists, lifecycle exceptions and exclusions in the linked source.

## [U08 — Permissions](../../../old/baseline-e058b9c/Docs/G1/PERMISSIONS.md)

Separate access, sensitive actions, authentication and user intent. Keep workspace, automatic and full-access modes distinct. Scope approvals to the action and resource. Prospective revocation affects future operations. Chat grants survive resets, not changes of profile or workspace. No selected automatic risk algorithm or approved live mode switching. Never silently drop requested isolation.

## [U09 — Delegation](../../../old/baseline-e058b9c/Docs/G1/DELEGATION.md)

Subagents share pilot permissions; specialists retain their own. Never delegate to bypass refusal. One direct specialist assignment per chat outside Kanban; independent subagents can run concurrently. Kanban supports dependencies, corrections and reserved acceptance. Stop or finish outstanding work before moving, archiving or deleting the chat. Only Kanban resumes a mission after shutdown.

## [U10 — Automation](../../../old/baseline-e058b9c/Docs/G1/AUTOMATION.md)

Schedules belong to a dedicated panel, independent of projects. Offer one-off, recurring and manual runs. Automated agents wait for approval and notify; model-free scripts use OS account rights. Record missed schedules without replay. Retain history, results and failure alerts. Never silently reassign after profile deletion.

## [U11 — Extensions](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md)

Install local and Git extensions and connect local or remote MCP services. Enable application features globally and tools per profile. Show rights, affected profiles and incompatibilities. Disabling a replacement restores the prior built-in feature and settings. No marketplace requirement.

## [U12 — Supervision](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md)

Show attention indicators beside chat names rather than on a dashboard. Inspect actual configuration, calls, retries, failures, available usage and costs. Test connections, identify missing settings and export redacted diagnostics. Do not fabricate unavailable metrics.

## [U13 — Settings](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md)

Prefer the project profile, then the personal choice, then Default for new chats. Support notification preferences, searchable settings, section resets and validation. Explain delayed changes. Notify about application updates and let the user initiate installation. No dedicated onboarding guide.

## [U14 — Interface](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md)

Navigate through the sidebar. Provide contextual selectors, suggested slash commands and reset confirmation. Handle large pastes. Review files, changes, plans and tasks beside chats, edit text and retain layout. No integrated terminal or simultaneous chat panes. Keep Git action scope visible.

## [U15 — Data](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md)

Preview manual cleanup by category including retained chat directories. Deleting history removes individual notes only, never profile notes or project files. Retain access to completed reports and deliverables. Export selected readable material without secrets or internal instructions. No integrated backup or scheduled cleanup.

## Reconciliation

[Review R01–R11](../../../old/baseline-e058b9c/Docs/G1/INVENTORY_U11_U15.md) clarifies modes and refusals (U08), mission limits and moves (U09), scripts and waiting (U10), fallback (U11/U13) and retention/export (U15). These outcomes supersede earlier open wording. [Worker workspace alternatives](../../../old/baseline-e058b9c/Docs/G1/PROFILES_AND_WORKSPACES.md) are not a storage decision. Preserve the difference between access, working area and delivery target. Check lifecycle and data ownership scenarios at G1.4.
