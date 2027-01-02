# G1.3 — Constraints

G1.3 baseline approved. Product verification pending. Actor: individual user. C = [brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line. E = [external constraints](../../../old/baseline-e058b9c/Docs/G1/EXTERNAL_CONSTRAINTS.md) line. U references use the [inventory register](../TRACEABILITY.md). Demonstrations remain pending; external dependencies require representative G3 evidence.

| ID | Constraint | Independent verification | Source |
| --- | --- | --- | --- |
| CON-001 | Native Windows use must not require WSL or MSIX. | Demonstrate a native session without either prerequisite. Remote control of DSHermes is excluded. | C3,159; E25 |
| CON-002 | Local work must not require a remote account. | Run a local turn through an already configured Strata service without cloud sign-in. Engine management is not required. | C47,159; E19; U04:7 |
| CON-003 | Included subscription usage is not interchangeable with separate API billing. | Verify actual quota attribution with the intended plan and model. Sign-in alone is insufficient. Test local and remote chats independently. | C47,122; E7,11,15 |
| CON-004 | Extra credits must be disabled until explicitly authorized per subscription. | Exhaust included quota on a test account without authorizing costs. Work must suspend, never switch to a paid API key. Check authorization isolation across subscriptions. | C122; U04:15,49 |
| CON-005 | Normal restart must not depend on remote session retention. | Resume an investigation with its objective, evidence and references when the former service session is unavailable. Do not equate this with crash recovery. | C5,55,163; E7,29–32 |
| CON-006 | The user retains control over installation and routine use. | Demonstrate installation, configuration and ordinary use without operator assistance. No prescribed packaging or onboarding wizard. | C167; E25; U13:22 |
| CON-007 | Personal browser state must never be reused for assistant browsing. | Confirm no personal session is inherited. Browser cleanup does not erase independently configured credentials. | C115; U07:32,68; U08:28 |
| CON-008 | Agent changes to instruction sources require direct, explicit user authority. | Check requests originating from a file, tool or another agent do not substitute for user authorization. | U05:29; U08:22 |
| CON-009 | External workspaces cannot be the primary working environment. | Distinguish occasional outbound access from hosting the project remotely or remotely controlling the application. | U07:35–36; E25 |
