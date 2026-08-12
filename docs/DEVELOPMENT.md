# Development and release

## Edit the Skill

The publishable Skill lives at `skills/project-memory-workflow/`. Keep the core workflow in `SKILL.md` and conditional detail in `references/`.

## Validate

When the official Skill Creator scripts and `PyYAML` are available:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py skills/project-memory-workflow
```

Portable fallback checks:

```bash
ruby -e 'require "yaml"; p YAML.load_file(ARGV[0])' skills/project-memory-workflow/agents/openai.yaml
ruby -e 'require "yaml"; text=File.read(ARGV[0]); front=text.match(/\A---\n(.*?)\n---/m) or abort("missing frontmatter"); data=YAML.safe_load(front[1]); abort("bad name") unless data["name"] =~ /\A[a-z0-9-]+\z/; abort("missing description") unless data["description"].is_a?(String) && !data["description"].empty?; puts "Skill is valid"' skills/project-memory-workflow/SKILL.md
rg -n 'TODO|YOUR_NAME' .
```

The `YOUR_NAME` placeholder is intentionally allowed only in the README clone example until the GitHub owner is known.

## Release

1. Run validation and review `git diff`.
2. Update `docs/PROJECT.md` when behavior changes.
3. Add a dated record to `docs/PROGRESS.md`.
4. Commit on `main`.
5. After a GitHub remote exists, push `main` and optionally tag a release such as `v0.1.0`.
