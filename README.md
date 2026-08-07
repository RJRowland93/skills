# Skills

My engineering standards and the Claude Code skills that enforce them, modeled after
[mattpocock/skills](https://github.com/mattpocock/skills).

`CLAUDE.md` holds the standards themselves (types, code structure, SQL, and the
feature/refactor workflow). The skills below operationalize specific parts of
that workflow — each one is a `SKILL.md` the model can reach for automatically
when the task fits, or you can invoke directly with `/<name>`.

## Installation

Symlink (or `npx skills add`) the skills you want into a project's
`.claude/skills/` directory, or point that project's `CLAUDE.md` at this repo's
standards directly.

## Reference

### Engineering

- **[adr](./skills/engineering/adr/SKILL.md)** — Write Architecture Decision Records in Michael Nygard's format when a significant technical decision has been made.
- **[characterize](./skills/engineering/characterize/SKILL.md)** — Snapshot existing behavior as tests before refactoring, so an accidental change breaks a test.
- **[data-model-review](./skills/engineering/data-model-review/SKILL.md)** — Audit types and SQL schemas for anemic entities, boolean-flag hell, and missing constraints.
- **[separate-concerns](./skills/engineering/separate-concerns/SKILL.md)** — Split a function or file into data, calculations, and effects, extracting pure business logic.
- **[shift-left](./skills/engineering/shift-left/SKILL.md)** — Audit a spec or PR for auth, security, and performance implications before implementation begins.
- **[vertical-slice](./skills/engineering/vertical-slice/SKILL.md)** — Decompose a feature into ordered, independently-shippable slices, each with a concrete completion test.
