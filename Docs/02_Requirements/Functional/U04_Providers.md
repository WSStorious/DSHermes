# G1.3 · U04 — Providers

**G1.3 baseline approved · Product verification pending.** Actor: individual user. Each capability is required within its stated scope. Verify by demonstration or inspection of the observed outcome. Check each variant independently; a partial result does not pass the row.

**C** = [client brief](../../../CDC/EN/DSHermes-CDC-Client-EN.md) line at `98de854`; **I** = [inventory](../../../old/baseline-e058b9c/Docs/G1/PROVIDERS.md) line unless prefixed with another domain. A dash identifies an inventory refinement without a direct client item. See the [register](../TRACEABILITY.md) for cross-domain dependencies and later evidence.

## Connections and model selection

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U04-001 | Use subscription access | Keep one active subscription per provider. Reauthentication does not replace the model or change billing source. | 47,122 | 7,11 |
| FR-U04-002 | Replace an account deliberately | Explain affected references before confirmation. Block replacement during affected turns or active Kanban involvement. Preserve valid settings. | 47 | 11 |
| FR-U04-003 | Register distinct named connections | Save a configured endpoint offline. Reject a duplicate. Allow independent addresses, protocols and authentication settings. | 47 | 12 |
| FR-U04-004 | Test a connection manually | Warn before a test inference that may consume quota. | 151 | 12 |
| FR-U04-005 | Identify available models | Discover models or enter an identifier manually. Distinguish equal names by connection and source. | 47,48 | 12,13,14 |
| FR-U04-006 | Inspect reported entitlement | Show available remaining quota, renewal, credit balance and consumption without inventing unknown values. | 121,122 | 15 |
| FR-U04-007 | Organize the catalog | Search grouped models and hide an entry. It remains manageable and visible where already in use. | 48 | 19 |
| FR-U04-008 | Choose reasoning effort | Chat overrides precede applicable profile choices, then native defaults. A Worker uses its profile or native default, not the pilot’s choice. | 48 | 23,24,26 |
| FR-U04-009 | Control context transfer | Within a source retain context. Before crossing sources offer retain, reset or cancel. Cancel leaves the original selection intact. | 49 | 30 |
| FR-U04-010 | Keep a suspended queue safe | Switching alone does not resume a queue. Choosing reset discards the queue but keeps recall. | 49 | 30 |
| FR-U04-011 | Switch to a smaller context window | Permit the switch and warn before sending while the context exceeds capacity. | 49 | 32 |
| FR-U04-012 | Refresh capabilities | Retain compatible preferences. No model-name prediction alone disables tools or prevents a Worker assignment. | 48 | 36,38 |

## Failure and recovery

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U04-013 | Preserve a temporarily unavailable selection | An offline connection does not silently cause a new model selection. | 48 | 42 |
| FR-U04-014 | Limit safe retries | (a) Only safe requests qualify. (b) Permit three retries after the initial request. (c) Count resends, not countdowns. (d) Without provider guidance start at 15 seconds and increase progressively. Provider guidance: FR-U04-030. | 17 | 46,53 |
| FR-U04-015 | Prevent duplicate processing | For an uncertain sent request suspend unless duplicate processing can be ruled out. | 17 | 47 |
| FR-U04-016 | Preserve interrupted output | Partial output remains visible and marked incomplete. | 17 | 48 |
| FR-U04-017 | Stop on uncovered costs | Insufficient credits or exhausted uncovered quota suspend work and notify without looping. | 122 | 49 |
| FR-U04-018 | Distinguish failures needing intervention | Invalid credentials prompt reconnection. Missing model, oversize context, unsupported settings and unknown errors do not trigger automatic retries. | 151 | 50,51 |
| FR-U04-019 | Interrupt waiting or retrying | Stop cancels waiting or interrupts the attempt. Exhaustion instead suspends the retained queue until an explicit choice. | 91 | 53 |
| FR-U04-020 | Contain Kanban quota exhaustion | Notify pilot and user. Preserve progress and active configuration. Only dependent work blocks; recovery requires explicit resumption. | 97,119 | 55 |
| FR-U04-021 | Distinguish activity from progress | A heartbeat alone does not count as progress. Elapsed and stale indications are not total generation deadlines. | 119 | 57 |
| FR-U04-022 | Use local inference | Connect to an independently running local model without managing its engine. Check Strata as the reference case separately from subscription access. | 47 | 7 |

## Additional inventory checks

| ID | User capability | Observable acceptance checks | C | I |
| --- | --- | --- | --- | --- |
| FR-U04-023 | Remove a connection safely | Warn about affected references before removal. Recreating the same endpoint never repairs old references automatically. | 47 | 14 |
| FR-U04-024 | Preserve connection references | Renaming or confirming an address change preserves connection identity where the reported provider is unchanged. | 47 | 13 |
| FR-U04-025 | Detect changed provider identity | A changed reported provider ID cannot silently rebind an existing selection. Equal IDs alone do not merge distinct connections. | 47 | 13 |
| FR-U04-026 | Recover after confirmed model removal | Require explicit selection after confirmed removal or replacement. Recreating the same name does not reactivate an affected Worker. | 48 | 42 |
| FR-U04-027 | Avoid false removal | A catalog omission alone never clears a saved selection. | 48 | 42 |
| FR-U04-028 | Inspect capability provenance | Distinguish reported, unknown and manually declared capabilities. Catalog conflicts are reported without silently rewriting saved preferences. | 48 | 36 |
| FR-U04-029 | Bound manual overrides (low priority) | Check per-model and per-connection restrictions and filling unknowns. Explicit unavailability cannot be overridden. A manual limit cannot exceed the reported server limit. | 48 | 36 |
| FR-U04-030 | Honor provider retry delays | For an eligible retry with a provider delay, show a cancellable countdown and wait for the full delay before resending. | 17 | 46 |
| FR-U04-031 | Continue after partial output | Allow a free-text follow-up without replaying the interrupted response automatically. | 17 | 48 |
| FR-U04-032 | Authorize extra spending separately | Check CON-004 independently for each subscription. A balance display or successful sign-in does not prove authorization. | 122 | 15 |
| FR-U04-033 | Preserve Worker model choice | Neither the mission nor the pilot overrides the Worker profile model. A missing required model prevents execution. | 48 | 23,24 |

## Reverse index — client to register

| C | Client item | U04 suffixes |
| --- | --- | --- |
| 17 | Ask a follow-up question, correct a request already in progress or queue an instruction for later. | 014, 015, 016, 030, 031 |
| 47 | Use models on my computer or through online services, including my ChatGPT subscription. | 001, 002, 003, 005, 022, 023, 024, 025 |
| 48 | Choose a model suited to the assignment and adjust its reasoning effort when that option is available. | 005, 007, 008, 012, 013, 026, 027, 028, 029, 033 |
| 49 | Switch models during an assignment and decide what information to share with the new service. | 009, 010, 011 |
| 91 | Stop work or redirect it without waiting for it to finish. | 019 |
| 97 | Organize a complex assignment into tasks, see how they depend on each other and distribute the work among several assistants. | 020 |
| 119 | Spot conversations that need my attention and understand what is blocking progress. | 020, 021 |
| 121 | Track usage, quotas and spending by conversation, model or provider when the information is available. | 006 |
| 122 | Use my existing subscriptions first and decide whether to spend extra credits. | 001, 006, 017, 032 |
| 151 | Test connections and identify settings that prevent an assistant or service from working properly. | 004, 018 |

## Boundaries for reconciliation

G3 must verify billing, capability reporting and progress signals. The proposed later delays and stale thresholds are not fixed guarantees. Do not apply inference retry timing to tools.
