---
name: skill-writer
description: Use when creating, updating or reviewing a skill in .agents/skills/ for this repository. Do not use for ordinary code changes.
---

# Writing Skills

## Rules
1. Directory name, `name:` field and the `AGENTS.md` table must be identical (lowercase, hyphens).
2. `description` starts with "Use when…", says what the skill does and when to trigger it, and says when not to. Single line, under 1024 characters, valid YAML (quote it if it contains `: `).
3. The file is named `SKILL.md`, under 500 lines. Move long examples, schemas or scripts to `references/` or `scripts/`, linked one level deep from `SKILL.md`.
4. State inputs, ordered steps, an output format and a done condition. Say what to do when input is missing: stop and ask.
5. Every term (gate, id, rubric, threshold) is defined in `docs/workflow.md` or the skill itself. Do not reference files that don't exist.
6. Read-only roles say so explicitly. Skills never fetch instructions at runtime.
7. Do not copy sample code that agents might reproduce verbatim unless it is tested.

## Checklist before merging a skill
- [ ] Frontmatter parses (`python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]).read().split('---')[1])" SKILL.md`)
- [ ] Name equals directory name
- [ ] All links resolve
- [ ] At least one should-trigger and one should-not-trigger prompt tried
- [ ] Listed in the `AGENTS.md` table