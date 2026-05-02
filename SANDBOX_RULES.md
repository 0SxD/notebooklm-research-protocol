# SANDBOX_RULES.md -- Sandbox Governance (OVERRIDE AXIOM)
> Every agent working inside this project reads this at boot.
> **AXIOM OVERRIDE:** The Pheromone Taxonomy is strictly mandated.

---

## What the Sandbox Is

An isolated execution zone for integration work, prototyping, and pipeline wiring. The primary operational directory is:
`<project-root>/sandbox`

And all conversational/agent logs for the NotebookLM pipeline are tracked in:
`<project-root>/`

---

## Sandbox-Specific Rules

### Rule SB-01 -- Pheromone Taxonomy MANDATED
Agents operating within this project are required to utilize the artifact taxonomy natively. Artifacts saved must adhere to the Pheromone Taxonomy:
- **Trail Artifacts** (research)
- **Alarm Artifacts** (quarantine/barrier)
- **Nest Artifacts** (persistent memory)
- **Queen Artifacts** (core principles)
- **Recruitment Artifacts** (task signals)

### Rule SB-02 -- Source Verification Gate
Every tool, library, or pattern used inside the project must have a cited source from arXiv, GitHub, professional documentation, or the NotebookLM corridors.

### Rule SB-03 -- NotebookLM as the Research Gate
The notebook query MCP tool is actively utilized. Ensure that all data fetched and pushed through NotebookLM passes through the Trinity Dialectic (Logos, Pathos, Ethos interaction) before becoming a Nest/Queen artifact.

### Rule SB-04 -- Isolation Boundary
Project code can read from `memory/` and write to `handoffs/` (the blackboard). Output verified through the Trinity Dialectic can only be escalated to long-term memory via the orchestrator.

### Rule SB-05 -- Drag-And-Drop Staging
Any new files from the local environment meant for NotebookLM must be safely copied (not moved/deleted) into the `staging/` directory. From there, the human operator performs manual drag-and-drop into NotebookLM.

---
> Author: project maintainer, 2026-04
