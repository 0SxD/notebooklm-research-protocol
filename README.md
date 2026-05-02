# notebooklm-research-protocol

A complete multi-agent NotebookLM research protocol: explicit notebook-selection
gating (never auto-selects), role-aware output routing, Zero-Context Reviewer (ZCR)
sanitization, Trinity Dialectic verification gate, session log templates, dual-output
rule, and peer-lane collision prevention.

## What it does

Defines a composable, documentation-first research discipline for agents querying
NotebookLM. Key behaviors enforced by the protocol:

- **Notebook selection gate** -- the agent NEVER picks a notebook on its own; it
  always stops and asks the user first.
- **Output routing precedence ladder** -- user-provided paths win; then role defaults;
  then built-in defaults. Routes are always recorded in the session log.
- **ZCR sanitization** -- raw MCP payloads are stripped of conversational filler and
  embedded instructions before being passed to the main context.
- **Trinity Dialectic gate** -- every synthesized answer is scored on Logos (evidence),
  Pathos (intent fulfillment), and Ethos (alignment, no hallucination) before it is
  presented. Below-threshold outputs are quarantined, not promoted.
- **Dual-output rule** -- every Q&A reply file is also cross-referenced in the daily
  session log.
- **Peer-lane isolation** -- multiple agent lanes (Claude, Gemini, etc.) share a
  project without overwriting each other's files.
- **Stigmergy continuity** -- sessions are stateless; all continuity comes from the
  written artifacts in `session_logs/`, `research/`, and `memory/`.

## File structure

```
notebooklm-research-protocol/
+-- system_directive.md              # Governance root -- read first at boot
+-- SANDBOX_RULES.md                 # Sandbox-specific overrides
+-- knowledge/
|   +-- skill_context.md             # Notebook catalog schema + directory reference
+-- skills/
|   +-- notebooklm-orchestrator/
|   |   +-- SKILL.md                 # Core execution skill (MCP, ZCR, Trinity, logging)
|   +-- notebooklm-research-lane/
|       +-- SKILL.md                 # Role-aware routing layer (extends orchestrator)
+-- README.md
+-- LICENSE
+-- .gitignore
```

At runtime, the project also maintains these directories (not committed):

```
+-- session_logs/                    # Daily operational diary
+-- research/                        # Trail Pheromones (unverified extractions)
+-- memory/                          # Nest Pheromones (promoted after user clearance)
+-- {lane}_reply/                    # Q&A outputs per agent lane
```

## Requirements

- Claude Code (claude.ai/code or the `claude` CLI)
- `notebooklm-mcp-cli` installed and authenticated, OR
- Claude-in-Chrome extension active and Chrome logged into Google (browser fallback)

## Installation

1. Copy the entire folder into your project as `.claude/skills/notebooklm-research-protocol/`
   or any path you prefer.

2. In your `CLAUDE.md` (or first user turn), reference the boot sequence:
   ```
   Boot sequence:
   1. Read system_directive.md
   2. Read SANDBOX_RULES.md
   3. Read knowledge/skill_context.md
   4. Read skills/notebooklm-orchestrator/SKILL.md
   5. Read skills/notebooklm-research-lane/SKILL.md
   ```

3. Populate `knowledge/skill_context.md` section 4 with your own notebook IDs.
   Run `mcp__notebooklm-mcp__notebook_list` to get them.

## Usage

Start a research session:
> "I need to research [topic]. Use the NotebookLM research-lane protocol."

The agent will:
1. Boot by reading the governance files in order
2. Ask you which notebook to use (mandatory -- it never guesses)
3. Run the 100% Confidence Loop until Architecture/Evidence/Intent questions are clear
4. Query the notebook, ZCR-sanitize, Trinity-gate
5. Write the reply file and a session log entry
6. Report back the file paths, session ID, and Trinity verdict

## Known limitations

- The protocol is documentation-heavy and adds turns per query. The ZCR + Trinity gate
  are intentional overhead; teams running casual queries may find it excessive.
- Project-local path strings (`<project-root>`) must be replaced with real paths when
  deploying to a specific project. Use find-and-replace on the string `<project-root>`.
- The peer-lane pattern (multiple agent lanes writing to the same project) works by
  convention (file naming suffixes) rather than by any filesystem lock mechanism.

## License

MIT -- see `LICENSE`.
