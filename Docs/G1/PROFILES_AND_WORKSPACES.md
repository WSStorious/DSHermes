# Conversations, profiles and workspaces

**G1 functional study — OPEN / PARTIAL** · U01.1, U02, U03, U08, U09 and U15

This study supplements the [roadmap](../ROADMAP.md) and [external constraints](EXTERNAL_CONSTRAINTS.md). It records product behavior and alternatives, not an ADR, a storage contract or a commitment to ship every feature in the first increment. Approval of this record does not select a worker architecture.

- **VALIDATED** — agreed behavior.
- **PREFERRED** — current direction, subject to review.
- **OPEN** — viable alternative or unresolved question.
- **DEFERRED** — decision awaits another functional domain.

## U01.1 / U02 — Conversation workspaces · VALIDATED

A conversation needs no project or manual workspace setup. The application supplies an individual working directory per independent chat, not a shared catch-all directory. Separate directories prevent accidental filename collisions; they do not by themselves enforce access control. See [U01](CONVERSATIONS.md) for the complete conversation inventory and deletion rules.

| Event for the same chat | Active workspace | Project instructions |
| --- | --- | --- |
| Create in project X | Project X | X |
| Detach from X | `.dshermes/workspace/chat/{chat_id}` | None |
| Attach to Y | Project Y | Y |
| Detach again | Same individual chat workspace | None |

A chat created outside a project starts in its individual workspace. A direct X-to-Y move is also supported. Paths in this study are illustrative, relative to the user data area, outside the installation directory. The project workspace takes precedence while attached. A missing primary directory blocks new turns without detaching the chat. See [U02](PROJECTS.md) for recovery and additional folder grants.

The chat keeps its identity, history, profile, model and permission mode. Moving it does not move files, purge previous project information or grant cumulative access. Under Workspace Only, the primary workspace changes from X to the individual directory to Y, never their union. Additional folder grants follow the current project. Historical instructions and approvals are not new grants. Block moves while a turn is active or messages are pending.

## U03 — Profiles

### Common behavior · VALIDATED

A profile is a reusable configuration, not a conversation, project or running instance. Common system instructions are independent of profiles. A customizable generalist profile is selected by default without setup. Selecting a specialist replaces the generalist; it does not inherit the generalist's instructions. Returning to the default selects that profile again. All profiles share a functional baseline, not necessarily identical tools, skills or permissions.

Several chats in one project may use different profiles and share the project's instructions without sharing their chat histories. A pilot can answer an informal question without activating a project workflow. Changing profiles in place is desirable, not mandatory. Session recreation remains possible. Context transfer, instruction precedence and memory inheritance are not settled. Per-chat memory settings with profile defaults remain a candidate only.

### Proposed profile usage rules · OPEN / PARTIAL

The working model uses an exclusive eligibility flag. It controls where a profile can be selected, not the underlying execution engine. The names below describe behavior, not a configuration schema.

| Property | Interactive profile | Worker profile |
| --- | --- | --- |
| `IS_A_WORKER` | `False` | `True` |
| Selectable in a user chat, with or without a project | Yes | No |
| Selectable as Kanban assignee | No | Yes |
| `BASE_MODEL` | Conversation default, overridable in chat | Required for the worker |
| `BASE_PERMISSION` | Default permission mode | Reference mode; whether it is a ceiling remains open |
| Profile-owned work area under the preferred option | None | Persistent worker area |

The ability to assign work is distinct from eligibility to receive it. A pilot can delegate without being a worker. Cloning a conversational profile into a worker variant would allow different instructions, model and permissions without exposing the worker in the chat picker. Clone semantics, shared resources and handling of existing assignments after a profile change remain open. No hybrid mode is required by the current proposal.

Profile resources (instructions, skills, settings and possible memory) are not working files. The reason to retain a worker work area is to preserve intermediate work without cluttering the project, not simply to store profile configuration.

## U09 — Worker workspaces · OPEN / PARTIAL

A worker must be able to receive a Kanban mission without the user creating or managing a worker chat. The pilot defines the objective, scope and expected deliverables. The worker may flag useful out-of-scope findings but must not act on them without an expanded mandate.

### Question 1: Where are working artifacts kept?

All five options remain candidates. IDs are local to this table.

| ID | Arrangement | Benefit | Cost or limitation | Status |
| --- | --- | --- | --- | --- |
| W-A | Mission workspace only; no worker-owned area | Minimal setup | Intermediate files can clutter the target; retention depends on the mission | OPEN |
| W-B | One persistent area per worker profile | Simple reuse across missions | Collisions and cross-project mixing | OPEN |
| W-C | Persistent area per worker profile, subdivided by mission | Retains evidence while separating concurrent work and keeping projects clean | Retention and access boundaries still needed | PREFERRED |
| W-D | Temporary scratch area per mission, no persistent worker area | Disposable and easy to separate | Evidence and deliverables must be preserved before cleanup | OPEN |
| W-E | One area per worker/project pair | Project-specific reuse | Concurrent missions can collide; projectless work needs a rule | OPEN |

Illustrative W-C path: `.dshermes/workspace/worker/{worker_id}/{mission_id}/`. Stable IDs would avoid binding storage to a mutable profile name. Directory layout alone does not isolate missions or authorize reading prior artifacts.

### Question 2: Where may the worker intervene?

These choices are independent of W-A through W-E. A worker-owned directory does not determine the mission target.

| ID | Approach | Trade-off | Status |
| --- | --- | --- | --- |
| M-A | Substitute the mission workspace for the personal area during execution | One active root, but working artifacts may no longer be writable in the personal area | OPEN |
| M-B | Keep the worker area for intermediates and a mission target for authorized changes or deliverables | Direct intervention without project clutter; requires clear rights for both areas | PREFERRED |
| M-C | Work on an isolated copy and integrate reviewed changes later | Limits direct collisions; adds synchronization and integration costs, especially outside Git | OPEN |
| M-D | Define grants per resource for each mission | Precise but potentially burdensome; can complement other approaches | OPEN |

The pilot naming a target does not by itself authorize access. Defaulting to the delegating chat's workspace and retaining that selection if the pilot moves are candidates, not decisions. Artifact location, access rights and integration strategy must be evaluated separately.

### Scenarios for later review

- **Standalone script:** a worker produces and tests a small script and returns it as a deliverable. A project write grant should not be necessary just to return a file. Compare scratch delivery with retained evidence.
- **Project diagnosis:** keep reproductions, working notes and raw results outside the project. Only the requested fix and agreed deliverables belong at the mission destination.
- **Two concurrent missions:** the same worker profile serves projects X and Y. Check artifact collisions, unintended access to prior work, and conflicting writes to shared targets. Separate artifact directories do not solve simultaneous edits to the same project file.

## U08 / U09 — Permissions · DEFERRED

Define the permission selector in U08 before resolving delegation in U09. U02 excludes a global read-only agent mode, including for workers. Read Only remains valid for additional folders. A functional brief limits what the worker is asked to do; enforceable restrictions limit what it can actually do. A completed turn is not proof of mission acceptance.

The earlier read-only pilot example is superseded. The open question is how to handle a mission requesting access beyond the pilot's direct scope. Compare:

| Candidate | Benefit | Risk |
| --- | --- | --- |
| Cap the worker at the pilot's direct rights | Simple limit on indirect escalation | Prevents deliberate separation of review and implementation |
| Use the worker's own permission mode and a pilot-defined target | Simple starting point for evaluation | May allow indirect actions the pilot was not authorized to request |
| Separate direct and delegable rights; constrain by worker rights and mission scope | Can support deliberate delegation without direct write access | More configuration, harder to explain; not an approved policy |
| Require user approval for a mission-specific increase | Explicit authorization | Repeated approvals may defeat the supervision goal |

No candidate is selected. Evaluate whether the user can understand effective rights before execution, restrict a mission without editing a profile, and prevent implicit escalation. Do not assume filesystem, network and command permissions form a single ordered scale.

### Revisit before closure

- **U03:** stable identity, cloning and changes to a profile in use, including deletion. Projectless missions remain open under U09.
- **U08:** default versus ceiling, temporary restrictions, effective access to artifacts and targets, and visibility of the reason for a denial.
- **U09:** target selection, nested delegation, moves during active work, concurrency and integration of results.
- **U15:** retention, cleanup, access to past artifacts and preservation of evidence before deletion.
