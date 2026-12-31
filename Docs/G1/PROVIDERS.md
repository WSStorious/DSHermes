# U04 — Providers and models

Validated for G1.2 inventory, not a feasibility result or implementation mandate. Read with [external constraints](EXTERNAL_CONSTRAINTS.md), [conversations](CONVERSATIONS.md), [projects](PROJECTS.md) and [profiles](PROFILES.md).

## U04.1 — Access, connections and consumption

ChatGPT subscription quota is the remote priority. Other remote providers are not specified. Separate API billing is secondary, not an equivalent fallback or a required integration. Strata is the local reference; DSHermes does not manage inference engines.

Reference evidence, not tests of DSHermes: [Codex](https://developers.openai.com/codex/auth) distinguishes subscription and API access. [Hermes](https://hermesagent.com/docs/integrations/providers) documents named custom providers. [DeepSeek Harness UI expectations](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/apps/web/tests/expected/models-settings/catalog-inputs.expected.md) illustrate credential detection. Reported quota and credit displays do not prove control over billing.

- One active subscription per provider. Reauthentication does not replace a model. Replacing the account requires confirmation explaining that existing references will use the new account. Block replacement during affected turns or active Kanban participation. Keep source, model, effort settings, context, profiles and automations unchanged unless the model reference becomes invalid. No automatic account or billing fallback.
- Allow multiple named, distinct endpoints, not duplicates. Configure address, protocol, applicable authentication and models. Save offline. Offer a manual test and warn before any test inference that may consume quota. Support discovery and manual model IDs.
- Distinguish the engine-reported provider ID, when available, from connection identity and editable display name. Different servers can report the same provider ID. Renaming or confirming an address edit preserves connection references; a changed provider ID denotes a different provider. Do not silently rebind. Handling absent IDs and endpoint equivalence requires protocol evidence.
- Select a model under its source and connection, even for identical model names. This supersedes resolving a bare model name at launch. No implicit routing between endpoints. Warn about affected references before endpoint deletion. Deleting and recreating the same endpoint never repairs old references automatically.
- Display quota remaining, renewal, additional credit balance and actual consumption mode. Extra credits on the same subscription require prior per-subscription authorization, off by default. Otherwise suspend at exhaustion. Never switch to an API key. Verify attribution and enforceability in G3; do not claim a spending safeguard based on a balance display alone.

## U04.2 — Selection and capabilities

Show configured models grouped by source, searchable and individually hideable across the application. Hiding a source/model entry affects ordinary pickers only. Keep management access, active model visibility and existing uses.

| Setting | Chat | Worker |
| --- | --- | --- |
| Model | Selector overrides initial profile choice; require selection before sending if absent | Profile required before use; no mission override |
| Reasoning effort | Explicit chat choice, then applicable profile setting, then native default | Profile setting, otherwise native default; no pilot or mission override |

No extra global or custom-endpoint effort preference. With no override, leave the engine default in effect. A project does not override the model. Changing profiles preserves the chat model and permission mode.

### Switching models

Respect the [instance freeze](../ROADMAP.md). Within a source retain context. Before transferring to another source, ask whether to retain context or reset; allow cancellation. No separate privacy prompt. Switching while a queue is suspended preserves it without resuming. Choosing reset applies the full U03 reset rules, including discarding the queue but keeping input recall.

Allow a switch to a smaller window. Warn before sending and keep the warning until the context fits. Let the user compact, reset or switch again. No silent truncation or automatic compaction specifically for switching. This supersedes earlier compaction-first proposals. Ordinary compaction and recovery when the target cannot process the old context follow [U06](CONTEXT_AND_MEMORY.md).

### Capability changes

Refresh reported capabilities with the catalog. Keep compatible preferences and report conflicts without silently rewriting saved values. A manual context limit can reduce, never exceed, the server limit. Restrict reported capabilities or fill unknowns per model and endpoint, but never override explicit unavailability. Manual controls are low priority. Distinguish reported, unknown and manually declared values.

Do not predict task feasibility, block a Worker or disable profile tools automatically based on model compatibility. The agent explains limitations it encounters; surface actual provider errors. A hypothetical HUD example is not an interface requirement. The freeze protects DSHermes configuration, not external provider behavior. If an external change prevents execution, use U04.3.

## U04.3 — Availability, retry and progress

Keep selection during temporary or uncertain loss, including offline servers, unloaded models, expired authentication or quota exhaustion. A catalog omission alone proves nothing. Confirmed model ID removal or replacement, or deliberate endpoint deletion, leaves affected selections **without a model**. Require explicit reselection even for a namesake. An affected Worker cannot run until reconfigured.

| Event | Behavior |
| --- | --- |
| Confirmed temporary overload, rate limit or safe transient network failure | Retry only when repetition is safe. Honor the full provider delay with a visible, cancellable countdown. |
| Sent request, outcome unknown | Retry only with a guarantee against duplicate processing. Otherwise suspend, explain uncertainty and leave retry to the user. |
| Partial response interrupted | Preserve and mark partial output. Let the user continue in free text. No automatic replay or dedicated recovery wizard. |
| Exhausted allowance without authorized coverage, insufficient credits | Suspend and notify; no retry loop. |
| Invalid authentication | Request reconnection. |
| Missing model, excessive context, unsupported parameter or unknown error | Surface the problem without automatic retry. |

Allow three retries after the initial request. Each resend counts, not the countdown. Without provider guidance start at 15 seconds and increase progressively (30 and 60 seconds are proposed subsequent values). Stop cancels waiting or interrupts the active attempt, discards pending messages and preserves input recall. After exhaustion preserve and suspend the queue. A new user submission can start a fresh cycle. Recovery alone never resumes execution.

For Kanban quota exhaustion, preserve progress, notify pilot and user, keep configuration frozen and block dependent work only. Independent workers continue. Resume explicitly after replenishment or interrupt before reconfiguration.

Distinguish transport activity from actual progress. Reference thresholds: show elapsed time at 60 seconds; mark stale at 900 seconds. Neither is a total generation duration limit. Heartbeats and partial SSE frames do not by themselves establish progress. Defer timer reset signals and automatic interruption until protocol behavior is understood.

## Follow-ups and G1.3 coverage

- U06: preserve native capabilities; [route-specific mechanics](COMPACTION_EVIDENCE.md) require later evidence. U09: mission suspension and resumption. U13: configurable timing and retry settings.
- G2/G3: qualify error codes, stream events, provider identity, capability reporting and reliable evidence of model removal. G3: verify plan eligibility, quota attribution, credit visibility and control before relying on them.
- Exercise account replacement with retained and invalid IDs; duplicate model names across endpoints; switching with a suspended queue and a smaller window; Stop during backoff versus retry exhaustion; heartbeat-only streams versus long productive inference; quota exhaustion with dependent and independent workers.
