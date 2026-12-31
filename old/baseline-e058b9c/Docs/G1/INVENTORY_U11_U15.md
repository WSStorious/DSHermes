# G1.2 — U11–U15 and cross-domain review

Validated for inventory only. These decisions resolve earlier open references and take precedence over provisional checklists. They do not select a delivery strategy. Review identifiers R01–R11 trace the final clarifications, not implementation tasks.

## U11 — Extensions

- Allow adding and replacing application capabilities, including tools, services, chat commands, panels and views. Install personal or third-party extensions locally or from a Git URL. Support local and remote MCP servers.
- Share installations across the application. Enable application features globally and select agent tools by profile. Show capabilities, required permissions, incompatibilities and affected profiles before changes. Activation does not grant authorization.
- Disable without uninstalling, or remove. **R07:** disabling a replacement restores the built-in feature with its previous settings. No marketplace requested. Extension updates and rollback are not requirements; distinguish application updates below.

## U12 — Supervision and diagnostics

- Show provider, tool and extension status. Indicate attention, waiting or blockage beside each conversation name, not on a separate dashboard. Keep automation alerts independent of chats.
- Inspect actual profile, provider and model including changes, effective instructions, permissions and tools. Show an action timeline with inputs, outputs, errors, retries and fallbacks. Protect secrets. Historical instruction records are diagnostic only, never conversation retrieval.
- Where available, inspect tokens, cache usage, cost, remaining quotas, latency and duration over a chosen period by conversation, provider/model or overall. Do not invent missing measurements.
- Test provider/service connections, validate configuration, identify missing elements and export a redacted diagnostic report. No global process/agent list, error-rate dashboard, profile statistics or log search requested.

## U13 — Settings and application updates

- Select a preferred startup profile. **R06:** for new chats prefer the project's configured profile, then the user's preference, then Default. Distinguish an unset preference from the explicit fallback to Default after deleting a referenced profile under [U03](PROFILES.md). Existing chats never silently change profiles.
- Configure notifications and sounds. Search settings, distinguish customized from default values, reset by section and flag invalid settings before application. Indicate when a restart or new chat is required. Preserve existing provider retry decisions.
- Notify users of application updates and let them initiate installation in DSHermes. No dedicated first-run guide. No additional language, standalone working-folder or preferences transfer requirement.

## U14 — Interface and usability

- Switch chats via the sidebar. Beside the conversation, inspect project files, edit and save text, review agent changes and consult plans and tasks. No separate chat windows, tabs, side-by-side chats or interactive terminal requested.
- At the composer expose the active profile, provider/model, reasoning effort and permission controls when allowed. Offer slash commands with suggestions and confirm context reset. Offer a collapsible editable block or attachment when pasted text exceeds the visible input height. No command palette or new shortcut system required.
- Keep commit, push and pull controls low priority. Show actual scope, particularly branch-wide effects beyond the displayed project subtree. Distinguish Git changes from agent edits.
- Light, dark and system themes; hide or resize panels and remember layout. No separate zoom requirement.

## U15 — Data management

- Show storage use by category. Preview selected data before manual cleanup: caches and temporary files, diagnostics and historical instruction records, detailed tool results, completed mission working files excluding deliverables, and retained individual directories no longer attached to chats (**R08**). Never treat project directories as disposable chat storage. No scheduled cleanup.
- **R05:** deleting chat history also deletes individual notes, even when keeping files. Never delete profile notes this way. Preserve the two deletion choices in [U01](CONVERSATIONS.md).
- Retrieve mission reports and deliverables from the conversation. **R09:** export readable exchanges with optional mission reports, tool calls/results and attachments. Exclude secrets and internal instructions. This is separate from context handoff and diagnostic export. No built-in backup, restore or profile transfer requested.

## Earlier domains — review outcomes

- **R01 / R02 — [Permissions](PERMISSIONS.md):** changing profile preserves the visible chat mode, even N3, but invalidates additional chat grants. Never delegate to evade refusal. Forward explicit prohibitions to all relevant participants. A refusal alone does not impose a new global restriction on other profiles.
- **R03 / R11 — [Delegation](DELEGATION.md):** wait for completion or explicitly stop outstanding delegated work before archiving, deleting or moving its chat, even between pilot turns. Outside Kanban allow one active specialist mission per chat, not one per application. Parallel subagents remain possible.
- **R04 / R10 — [Automation](AUTOMATION.md):** a model-free script uses the executing account's OS rights, not an agent permission level. An automated agent needing user authorization waits and notifies the user. Record missed schedules while the runtime was off for inspection and manual launch, not automatic replay.

## Coverage for G1.3

Trace disabling a replacement; a model change followed by diagnostic export; project preference removal; an agent waiting for approval versus a scheduled script; missed runs; moving a chat during delegation; retaining files after deletion and later previewing cleanup. Check that clearing technical details does not erase mission deliverables and that readable exports do not disclose secrets.
