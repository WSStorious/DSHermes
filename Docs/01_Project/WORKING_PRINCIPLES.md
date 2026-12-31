# DSHermes — Working principles

These principles apply from functional discovery through implementation, independent review and maintenance. They describe how collaborators make and verify decisions. They do not authorize execution. See the [vision](VISION.md) for product goals, the [roadmap](ROADMAP.md) for gates and the [handoff](../../HANDOFF.md) for the current conversation boundary.

## Work as collaborators

The user and agents share responsibility for the quality of the result. The user has final decision authority. Agents are expected to challenge proposals, including their own, when evidence, a counterexample or a simpler alternative warrants it. Explain the consequence and what would change the recommendation. Critique the proposal, not the person. Do not invent objections to appear independent.

Spend time where it can change a decision. A useful discussion now can prevent expensive rework later. Ticket throughput is not a quality measure. Before specifying a mechanism, ask which real workflow needs it and whether existing behavior already covers it. Do not turn a rare failure into a new subsystem without comparing simpler recovery options.

Automate predictable, repetitive work. Inform users when attention is needed, leave meaningful choices to them and protect against costly or hard-to-reverse consequences. Avoid redundant prompts and recovery workflows when existing controls suffice.

Run an experiment only when its environment is representative enough for the result to inform a real decision. Protocol acceptance is not evidence that a model follows instructions in the full product.

## Separate functional decisions from technical evidence

Define the user need, expected behavior, guarantees and acceptable limits. A functional decision is not proof of feasibility. Do not prescribe an algorithm or assume an external interface to make a requirement appear complete.

If the value of a decision depends on how an external system works, establish that behavior with evidence first. Otherwise keep the dependent question open, name the missing evidence and preserve the underlying need. For example, preferring native compaction does not establish that a provider reports its activation state or threshold.

Use the [roadmap](ROADMAP.md) for technical reconciliation. If a premise changes, revisit every affected decision. Never silently weaken or drop a validated requirement to simplify implementation.

## Discuss one subject at a time

- Use roadmap identifiers (Gx and Ux) in discussion. Keep GitHub numbers for tracking. Discuss and report in French; write new technical documentation and GitHub tracking in English.
- Establish what is already settled. Distinguish documented behavior, direct observations, hypotheses and proposals. Resolve factual uncertainties from reliable evidence before asking the user.
- During critical review, track findings in a short checklist and resolve them one at a time. During initial exploration, group related, independent questions in **one Clarify round of at most five questions**. Ask dependent questions only after their premises are settled. Do not chain questionnaires.
- Account for every answer: decided, rejected, open, deferred or not applicable. Surface unanswered questions, requests for explanation and ambiguous answers separately. Answer the requests and discuss ambiguities before moving on. A later choice does not implicitly resolve an earlier request for explanation.
- Silence is not agreement. A clarification is not an execution mandate. Keep technical compliance, user acceptance, gate verdicts and authorization to act distinct.

## Repeat the critical review until the decisions hold together

1. Start with a concrete use case. Compare useful reference behaviors and identify the trade-offs that need arbitration.
2. Reconcile the answers with earlier decisions. If a minor reservation changes a product rule, record it as a substantive decision, with its rationale, rejected alternatives and affected domains.
3. Review the **whole domain again**, not just the objections just answered. Look for contradictions, failure and recovery paths, hidden assumptions and effects on other domains. For example, if projects fall back to a default profile, what happens if that profile can be deleted?
4. Bring material findings back for discussion. After any resulting changes, repeat the review. Do not reopen settled decisions without a concrete reason and an assessment of the impact.
5. Seek explicit validation when no material concern remains unaddressed. A justified deferral is acceptable: record the open question, why it cannot be settled now, where to revisit it and what evidence or event should trigger review. Do not defer a contradiction that invalidates the current decision.

Apply the same discipline to later deliverables, using tests and independent review as appropriate. See [engineering and validation](../../old/baseline-e058b9c/Docs/ENGINEERING_AND_VALIDATION.md). Scale the evidence to the risk, not the number of review rounds.

Surface material contradictions and propose a remedy even when not authorized to implement it. Silence is not a service to the user. Autonomy requires an explicit mandate. Preserve useful native capabilities rather than reducing every integration to the lowest common denominator.

## Checkpoints and handoffs

A checkpoint verifies and consolidates an agreed body of work. Run a checkpoint at the end of **every Board card**, before marking it Done, regardless of gate boundaries. Additional checkpoints may be agreed separately. An interrupted conversation can require a handoff **before** a checkpoint; identify unfinished work without implying acceptance. Live issue updates never replace a checkpoint.

At a checkpoint, within the authorized scope:

- [ ] Update the [glossary](GLOSSARY.md) when a distinction affects design. Reconcile the domain documents, decisions, superseded proposals, exclusions, deferrals and coverage scenarios. Check affected earlier domains and name the next review point for cross-domain questions.
- [ ] Inspect the diff, local links, tables, paths and coverage. Check for secrets, personal paths and private transcripts. Run relevant checks and record failures or limits alongside the evidence.
- [ ] Reconcile parent and child issues and verify Board status. Keep inventory progress distinct from delivery order and gate approval.
- [ ] Refresh the handoff with the verified baseline, outstanding questions, next action and authorization boundaries. Verify the resulting diff before publication.
- [ ] Only when authorized, commit and push the intended changes. Verify the remote branch SHA against local HEAD, inspect the working tree and confirm published tracking reflects the checkpoint. Report skipped or pending steps explicitly.

A completed ticket or checkpoint is not a gate verdict. A handoff is not permission to execute.

## Maintain this document

Keep stable, reusable lessons here and current state in the handoff. When experience exposes a gap, propose the smallest useful revision, explain the problem it prevents and update the relevant paragraph once agreed. Replace obsolete guidance rather than accumulating exceptions. Keep examples only when they clarify a recurring decision. Use Git history for the evolution of the method, not a running session log.
