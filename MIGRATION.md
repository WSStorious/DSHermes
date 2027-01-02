# Documentation migration — recovery log

Baseline: `e058b9c60120d12f576d37625057cb216a6ca430` plus the untracked `Docs/CLIENT_REQUIREMENTS.md`. Never discard local work, reset the tree or amend originals. The migration publication was separately approved. No standing authorization for future publication or automatic checkpoints.

1. DONE — 32 originals copied byte for byte, including the untracked draft. `sha256sum -c --quiet old/SHA256SUMS` passed. Archive text conversion disabled. Never replace this snapshot.
2. DONE — CDC/EN and CDC/FR separated and verified against originals. English is authoritative. UML in Docs/03_Functional_Analysis/EN; FR only on request.
3. DONE — Original Docs directory preserved intact in the verified baseline. Active project guidance, inventory synthesis, feasibility notes, register scaffold, UML plan and ADR template created. See README.md. Detailed decision-to-requirement reconciliation is pending G1.3, not implied by file migration.
4. DONE locally — Roadmap, handoff and active links updated. Verified 99 local link targets, Markdown table widths, SVG XML and archive checksums. No exhaustive requirements coverage claimed.
5. DONE — Migration published at `28ea5da`; remote main and archive integrity verified. Follow the [current roadmap](Docs/01_Project/ROADMAP.md) for subsequent gate changes and tracking.
