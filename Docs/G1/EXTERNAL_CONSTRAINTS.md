# G1.1 — External constraints and runtime lifecycle

Approved framing for [G1](../ROADMAP.md), not a final technology selection or evidence of successful integration. Apply the [design principles](../VISION.md) to each candidate.

## First increment: two independent conversations

DSHermes owns conversation history and context assembly. After a normal shutdown, the user must be able to continue in the same conversation without reconstructing the objective, findings or references. This must not depend on a provider retaining a session. Cross-provider delegation is not required for this increment.

### Remote inference

Prefer direct OpenAI Responses access using the included ChatGPT plan allowance. OAuth is preferred, not mandatory. A supported alternative must reach the same offering; separately metered API usage is not an equivalent fallback. Keep Codex app-server as a secondary integration candidate, not a required dependency.

The [documented plan-access flow](https://developers.openai.com/siwc/token-sharing-open-source) distinguishes identity from permission to use the plan. The [preview limitations](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations) require streaming and disabled response storage over HTTP. Supply the required context on each request. Do not assume that every model, parameter or tool is available.

**Economic checkpoint before substantial investment:** verify eligibility, intended models and actual quota attribution. Check [credit permissions](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) separately. Successful authentication alone proves none of these. Do not silently switch billing paths.

### Local inference

Use a configurable endpoint: base URL, protocol, model and applicable authentication. Strata serving Chat Completions is the reference case, not a core dependency. DSHermes does not start, stop or reconfigure the engine. Engine-specific telemetry is optional.

[Strata documents several protocols](https://github.com/Niko1221/Strata/blob/464a7bde8c67caf98a65a971fa8bc9856720941c/docs/AI_REFERENCE.md); that does not imply behavioral parity. Changing compatible servers should require configuration only. Adding a different protocol may require code and interface changes, but should not require rebuilding conversation handling or orchestration.

## Windows and product lifecycle

Target native Windows only, without requiring WSL or MSIX. Remote control from other devices is out of scope. These behaviors do not prescribe a process layout, packaging format or GUI framework.

| Event | Required behavior |
| --- | --- |
| Close the GUI window | Keep running in the background. Active turns and workers continue. |
| Explicitly quit | Stop execution and scheduling. Preserve progress and identify interrupted work. No external wake-up. |
| Restart | Restore interrupted turns as inactive, not successful. Do not resume them automatically. |
| User asks to resume | Check recorded progress and prior effects before continuing. Do not blindly replay operations with uncertain outcomes. |

Scheduled tasks are a product goal, not a first-increment requirement. They may trigger only while the runtime is active, with or without a visible window. This does not authorize automatic recovery of interrupted work. Crash recovery is outside the first-increment requirement.

## Proposed G2 checks — not yet executed

- On native Windows, test the [browser sign-in callback](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) on `127.0.0.1`, including an occupied preferred port, user cancellation and listener cleanup. Check denial of plan access and quota exhaustion without incurring extra charges.
- Demonstrate a streamed remote turn on the intended plan and a local turn without cloud sign-in. Check actual error reporting and unsupported settings. Switch compatible local endpoints without code changes.
- For each path, close and reopen the runtime and continue the investigation. Distinguish window closure from explicit quit during a turn. Verify that restarting alone never replays an interrupted action.
- Retain redacted evidence tied to the tested versions and effective configuration. No account credentials or machine-specific paths belong in the repository.
