# DSHermes — Resume at U03: Agent profiles

**Checkpoint after U02 (`d41ca0f`).** G0 passed. G1 is open; the current activity is G1.2, the functional inventory of the finished product. U03 is ready to start. No questionnaire is pending. No production development is authorized.

## First steps after a context reset

1. Check applicable workspace guidance, `git status --short --branch`, current HEAD and the remote `main` reference. Reconcile this snapshot with any newer decisions before acting. A handoff is not an execution authorization.
2. Read the [roadmap](Docs/ROADMAP.md), [vision](Docs/VISION.md) and [profile and workspace study](Docs/G1/PROFILES_AND_WORKSPACES.md). Check GitHub issues #4 and #7, including comments and Board status. Use the domain documents below for details rather than replaying the old conversation.
3. Resume **#7, not #3**. Start with a short comparison of profile creation and selection in Codex, Hermes and DeepSeek Harness. Separate documented behavior, observed behavior and proposals. Ask only about unresolved choices. A useful first question: when cloning a profile, what should be copied, shared or reset? Do not assume that credentials, history, memory or approvals transfer.

## Tracking snapshot

GitHub repository: `WSStorious/DSHermes`. Public GitHub Project: `WSStorious`, number 2. G1 parent #4 has 15 native sub-issues, not 15 independent gates. Two domains are complete; this measures inventory coverage, not effort.

| Status | Work | Reference |
| --- | --- | --- |
| Done | G0 #1; preliminary external constraints #2 | [External constraints](Docs/G1/EXTERNAL_CONSTRAINTS.md) |
| Done | U01 #5, six conversation topics | [Conversations](Docs/G1/CONVERSATIONS.md) |
| Done | U02 #6, five project topics | [Projects](Docs/G1/PROJECTS.md) |
| In Progress | G1 #4 and U03 #7 | [Profiles and workspaces: OPEN / PARTIAL](Docs/G1/PROFILES_AND_WORKSPACES.md) |
| Todo | U04–U15, issues #8–#19 | Working checklists, not approved requirements |
| Todo | G2 #3, formerly the architecture-first G1.2 discussion | Preserve the 17-domain sketch as a hypothesis only |

## U03 decision boundary

**Already agreed:** a customizable generalist profile is available without user setup. Common system instructions are independent of profiles. Specialists replace the generalist without inheriting its instructions. Profiles share a functional baseline, not identical access. Tool selection is per profile, not per chat. The project may preselect a profile for new chats only, never override the model. Deleting that preferred profile resets the project default to the generalist with notification. This does not resolve existing chats.

**Open or provisional:** review interactive versus worker-only eligibility, base model and permission defaults, profile identity, cloning, edits and deletion while in use. Hot switching is desirable, not mandatory. A worker mention is not a dispatch. Keep the preferred worker artifact area per mission distinct from the intervention target; alternatives are still open. No global read-only agent mode. Additional folders can be read-only.

**Do not solve prematurely:** U05 owns instruction priority and final naming (`dshermes.md` global vs `AGENTS.md` project). Only the active project root supplies project instructions. U06 owns memory inheritance. Define permissions in U08 before resolving delegation in U09. Keep U10 hidden-project automation, U14 Git controls and U15 orphaned directories on the follow-up list. Native worktree management is out of scope; flag a decision that would make it impossible, but do not build for it.

## Working agreement

- Keep user-facing discussion concise and in French. Write new technical documents and GitHub tracking in English. Use repository-relative file references. Never publish secrets, personal paths or raw private transcripts.
- Challenge proposals and explain concrete trade-offs. Specific implementations are acceptable. Favor localized future changes, not a generic framework. Rust is strongly preferred, especially for the core, not mandated. No architecture, API transport or language split is final.
- Work domain by domain. Compare the three references for useful behavior, not feature parity. Use short, self-contained Clarify rounds. Reconcile each answer explicitly: decided, rejected, open, deferred or not applicable. Silence, ambiguous answers and unanswered questions are not decisions.
- Inventory the whole product now. Functional priority is not delivery order. Refine behavior in G1.3, delivery scope in G1.4, then use representative workdays and cross-domain scenarios in G1.5 to find omissions. G1.6 requires an explicit verdict. A completed ticket is not a GO. G2 architecture, G3 feasibility, G4 readiness and G5 authorization are distinct.
- Keep decisions and checklists current in the relevant sub-issue. At each checkpoint consolidate the documents, reconcile prior decisions and deferrals, check local links, tables, coverage, paths, secrets and the diff. Within authorized scope, commit and push, verify remote SHA and working tree, update the parent and child issues, verify the Board and refresh the handoff. Live ticket updates do not replace checkpoint reviews.
