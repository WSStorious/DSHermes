# DSHermes — Standards baseline

Apply these references to the relevant work products throughout the [roadmap](ROADMAP.md). The following are project rules, not quotations or a declaration of certified compliance. Edition references identify the working baseline; verify applicable amendments, replacements and normative clauses before a formal assessment. Record changes and justified deviations with their impact and approval.

| Reference | Application and review evidence |
| --- | --- |
| NF EN 16271 (2013) | Client brief: express intended use, value, service functions and constraints independently of implementation. Review performance criteria and flexibility with the user. No full-text conformity assessment. |
| [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html) | Requirements engineering. Give each need a stable ID, source, actor, expected observable outcome and verification criterion. Separate constraints, exclusions and open questions. Check clarity, consistency, feasibility and bidirectional traceability. |
| [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/) | Model actors, goals and relationships in G1.4. Pair editable use case diagrams with nominal, alternative and failure scenarios. Use sequence, activity, component and state machine diagrams when warranted, not as mandatory G1 design artifacts. |
| ISO/IEC/IEEE 42010:2022 | Architecture description after strategy selection. Identify stakeholders, concerns, viewpoints, views, relationships, responsibilities, interfaces, constraints, decisions and rationale. Check consistency between views. |
| ISO/IEC 25010:2023 | Product quality model. Identify relevant quality needs, including reliability, security, performance efficiency and maintainability. Define measurement conditions and acceptance targets with stakeholders; flag unknown targets rather than inventing them. |
| ISO/IEC/IEEE 29119 series | Software testing. Use [concepts](https://www.iso.org/standard/81291.html) (1:2022), [processes](https://www.iso.org/standard/79428.html), [documentation](https://www.iso.org/standard/79429.html) and [techniques](https://www.iso.org/standard/79430.html) (2–4:2021). Trace strategy, scenarios, procedures, expected and actual results, anomalies and coverage to requirements. Assess other parts when relevant. |
| ISO/IEC/IEEE 12207:2026 | Software life cycle processes. Assign responsibilities, inputs, outputs, reviews and change control across definition, development, verification, validation, operation, maintenance and retirement. Preserve iteration and separate validation from execution authorization. |

## Application order

The approved bilingual client brief is the statement of need. G1.3 turns its needs and inventory decisions into independently verifiable requirements. G1.4 relates these to user goals and scenarios. G1.5 consolidates general functional specifications (SFG) before the G1.6 verdict. Detailed specifications (SFD) follow G3 by change block or release. Link design and test evidence later, without making solution choices part of the client request.

Use the [ISO catalogue](https://www.iso.org/standards.html) and OMG publications as primary sources. A reference list alone does not establish conformity.
