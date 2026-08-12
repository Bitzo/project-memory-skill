# Project overview

## Purpose

Project Memory publishes `project-memory-workflow`, a reusable Skill for maintaining AI-readable project context across software repositories.

The Skill supports OpenAI/Codex conventions through `AGENTS.md` and Claude Code conventions through `CLAUDE.md`. Shared product, development, progress, and decision facts live under `docs/` so tools do not maintain contradictory copies.

## Behavior

- Detect repository roots and applicable agent instruction files.
- Check for the canonical project-memory documents.
- Ask before initializing missing documentation during ordinary development work.
- Initialize immediately when the user explicitly requests project initialization.
- Preserve existing documentation and adapt to established repository structures.
- Require evidence-based context gathering, proportional verification, and dated progress records.

## Repository structure

- `skills/project-memory-workflow/SKILL.md`: trigger metadata and core workflow.
- `skills/project-memory-workflow/agents/openai.yaml`: Codex UI metadata.
- `skills/project-memory-workflow/references/`: conditional compatibility, file-design, and progress-template guidance.
- `AGENTS.md` and `CLAUDE.md`: this repository's own AI collaboration entry points.
- `docs/`: this repository's project memory.

## Current limitations

- The workflow has not yet been forward-tested across a representative set of public repositories.
- Tool-specific Skill installation and discovery behavior may change; users should verify against their installed tool version.
- Initialization relies on agent judgment and repository evidence rather than a deterministic scaffolding script.
