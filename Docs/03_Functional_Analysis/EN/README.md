# G1.4 — UML use cases and functional coverage

**Ready for modeling.** Start from the [approved G1.3 register](../../02_Requirements/TRACEABILITY.md). This directory is the single home for the model. The user must validate the deliverables before the [G1.5 general functional specifications and G1.6 verdict](../../01_Project/ROADMAP.md) and any transition to G2. Approval of this organization is not approval of the future model.

## Scope

Describe what external actors achieve with DSHermes. Define the system boundary before naming actors. Do not equate profiles, agents, modules or plugins with external actors by default. Keep the model neutral between DSH Custom and greenfield. No internal algorithms, architecture, release ordering or implementation decisions.

## Deliverables to produce after G1.3

| Path | Content |
| --- | --- |
| `Actors/README.md` | System boundary, external roles, goals and interactions. |
| `Diagrams/overview.puml` and `Diagrams/*.puml` | Editable PlantUML overview and focused diagrams grouped by actor goals. Commit matching SVG renders with the same base names for GitHub. |
| `Use_Cases/UC-001.md`, etc. | One concise description per coherent use case, with a stable identifier shared by diagrams and coverage records. |
| `COVERAGE.md` | Bidirectional mapping between inventory references, requirements and use cases, with explicit gaps, exclusions and rationale. |
| `OPEN_QUESTIONS.md` | Contradictions, dependencies, affected references, unresolved questions and their disposition. |

## Review method

1. Identify actors, goals and the product boundary. Group related capabilities into user outcomes rather than creating one diagram or case per inventory entry.
2. For each case record ID, goal, actors, trigger, preconditions, nominal flow, relevant alternatives and failures, observable outcomes, relationships and inventory references. Use UML include, extend or generalization only where their semantics apply. Record other dependencies in prose.
3. Walk representative workdays and retained G1 scenarios. Trace every in-scope capability to a case or an explicit gap. Trace every case back to inventory evidence or flag a proposed addition. Keep exclusions distinct from omissions.
4. Check diagram sources against SVG renders, identifiers, links and both directions of the mapping. Resolve material contradictions with the user or document explicit deferrals without silently changing validated requirements.
5. Present all deliverables for explicit user validation. Record the verdict and any remaining limits before drafting the G1.5 SFG. Validation does not authorize implementation.

English is the source. French counterparts are created only on request and reuse the English IDs. Include separate scenarios for subagent and specialist permissions, refusal and explicit prohibitions.
