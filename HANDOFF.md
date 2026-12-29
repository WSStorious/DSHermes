# DSHermes — Resume G1.2 at U04: Providers and models

G0 passed. U01–U03 validated for inventory only. G1 remains open. No questionnaire is pending. No production development is authorized. This handoff is not an execution mandate.

## Resume

1. Read the [working principles](Docs/WORKING_PRINCIPLES.md), applicable workspace guidance, [roadmap](Docs/ROADMAP.md) and [vision](Docs/VISION.md). Check Git status, HEAD, remote main and any newer decisions.
2. Verify WSStorious/DSHermes issues and comments against WSStorious Project 2. Expected: G1 #4 In Progress, U03 #7 Done, U04 #8 In Progress. Architecture #3 remains G2.
3. Read [external constraints](Docs/G1/EXTERNAL_CONSTRAINTS.md), [conversations](Docs/G1/CONVERSATIONS.md), [projects](Docs/G1/PROJECTS.md) and [profiles](Docs/G1/PROFILES.md). Begin U04 with a short comparison of Codex, Hermes and DeepSeek Harness for plan access and local endpoints. Then cover capabilities, selection, unavailable providers, retries and timeouts. Distinguish documentation from observation.

## Carry forward

- Use French and Gx/Ux identifiers. Show a short checklist of findings and address one at a time. One Clarify round at a time; stop for explanations. Repeat the full critical review before acceptance. Checkpoint every Board card.
- Remote OpenAI included quota and local Strata are independent first-increment needs. Provider-supported quota access without separate token billing requires evidence. Technical validation belongs to G3.
- Chat base model optional; select before first send if absent. Worker model required before use. No project override or assumed global fallback. Profile changes preserve chat model and permission mode. Respect the per-instance stability rule, including waiting Kanban participants.
- U03 follow-ups, the shared-skill fallback and G1.5 scenarios are in [profiles](Docs/G1/PROFILES.md). The [workspace study](Docs/G1/PROFILES_AND_WORKSPACES.md) remains partial. Resolve permissions before delegation. Preserve U05 naming, U06 memory, U10 hidden projects, U14 Git controls and U15 orphaned folders. Native worktree management is out of scope.
- Functional priority is not delivery order. G1.6 requires an explicit verdict. Architecture sketches remain hypotheses.
