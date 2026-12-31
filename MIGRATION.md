# Documentation migration — recovery log

Baseline: `e058b9c60120d12f576d37625057cb216a6ca430` plus the untracked `Docs/CLIENT_REQUIREMENTS.md`. Never discard local work, reset the tree or amend originals. No commit, push or automatic checkpoints authorized. Read this before the old handoff.

1. DONE — 32 originals copied byte for byte, including the untracked draft. `sha256sum -c --quiet old/SHA256SUMS` passed. Archive text conversion disabled. Never replace this snapshot.
2. DONE — CDC/EN and CDC/FR separated and verified against originals. English is authoritative. UML in Docs/03_Functional_Analysis/EN; FR only on request.
3. DONE — Original Docs directory preserved intact in the verified baseline. Active project guidance, inventory synthesis, feasibility notes, register scaffold, UML plan and ADR template created. See README.md. Detailed decision-to-requirement reconciliation is pending G1.3, not implied by file migration.
4. DONE locally — Roadmap, handoff and active links updated. Verified 99 local link targets, Markdown table widths, SVG XML and archive checksums. No exhaustive requirements coverage claimed.
5. PENDING publication approval — Review all untracked files including the archived local draft. Publish the entire migration together, never the tracked removals alone. Verify remote HEAD and archive integrity. Create G1.3 register issue on Project 2, renumber UML #23 to G1.4, update parent #4 and G2 #3 for G1.5 verdict. Leave G1 open and UML pending. No production authorization.
