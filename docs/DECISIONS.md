# Decisions

## 2026-08: Publish as a Skill collection repository

The repository is named `project-memory`, while the installable Skill remains under `skills/project-memory-workflow/`. This leaves room for future related Skills without changing the current Skill identifier.

## 2026-08: Share project facts across AI tools

Use thin tool-specific entry files (`AGENTS.md` and `CLAUDE.md`) and keep shared facts in `docs/`. This reduces drift while respecting different discovery conventions.

## 2026-08: Ask before implicit initialization

Missing documentation alone does not authorize repository writes. During ordinary tasks, ask whether to initialize. Explicit initialization prompts such as “初始化项目” or “init project” authorize the documented initialization workflow.

## 2026-08: Preserve existing documentation

Create only missing files and adapt to established layouts. Do not overwrite or replace existing repository documentation simply to enforce this workflow.
