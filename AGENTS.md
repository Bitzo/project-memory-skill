# Project Memory collaboration rules

## Before work

1. Read this file and `CLAUDE.md` when applicable.
2. Read `docs/README.md`, `docs/PROJECT.md`, and `docs/PROGRESS.md`.
3. Read the relevant Skill source, references, tests, and configuration.
4. Inspect Git status and preserve existing user changes.
5. Define the outcome, affected files, success criteria, and verification commands before editing.

## Editing

- Keep the reusable Skill under `skills/project-memory-workflow/`.
- Keep `SKILL.md` concise and put conditional detail in `references/`.
- Keep OpenAI/Codex and Claude behavior compatible without duplicating project facts.
- Do not add credentials, private URLs, tokens, or environment-specific secrets.
- Do not overwrite existing project documentation during initialization.

## After work

1. Validate YAML frontmatter and `agents/openai.yaml`.
2. Check documentation links and examples affected by the change.
3. Update current-state documentation and add a dated entry to `docs/PROGRESS.md`.
4. State what was verified and what still requires real-world testing.
