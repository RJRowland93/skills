# Repo conventions

This repo houses Randal's engineering standards (`CLAUDE.md` in each consuming
project links back here) and the Claude Code skills that enforce them.

Skills live under `skills/<bucket>/<skill-name>/SKILL.md`:

- `engineering/` — daily code work (the only bucket in use today)

Every skill in `engineering/` must have a one-line entry in the top-level
`README.md` and a matching entry in `.claude-plugin/plugin.json`'s `skills`
array — that array is what the Claude Code plugin actually ships.

Each `SKILL.md` starts with YAML frontmatter (`name`, `description`) followed
by the skill body. The `description` is what the model reads to decide
whether the skill applies, so write it as a trigger condition ("Use when
X"), not a marketing blurb.

When adding a new skill:

1. Create `skills/engineering/<name>/SKILL.md`.
2. Add it to `.claude-plugin/plugin.json`'s `skills` array.
3. Add a one-line entry to `README.md`.

To use these skills in another project, either install the plugin
(`/plugin install skills` once this is added to a marketplace) or symlink
`skills/engineering/*` into that project's `.claude/skills/`.
