---
name: adr
description: Writes Architecture Decision Records (ADRs) in Michael Nygard's format — context, decision, consequences — and saves them to docs/adr/. Preserves the reasoning behind technical decisions for future maintainers who will ask "why is it this way?" Use when a significant technical decision has been made, when documenting a design choice, or when an architectural discussion should be recorded.
---

# ADR

## What this produces

A dated, numbered markdown file capturing: the situation that forced a decision, what was decided, and the full consequences — including downsides. Written for the future maintainer who wasn't in the room.

The format was proposed by Michael Nygard: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

## Process

1. Identify the decision — from the current conversation, a PR description, or a question
2. Check `docs/adr/` for existing files; increment the sequence number
3. Write context first (what forced a decision?), then the decision, then consequences
4. Create `docs/adr/` if it doesn't exist
5. Save to `docs/adr/ADR-NNNN-short-kebab-title.md`

## Template

```markdown
# ADR-NNNN: [Short descriptive title]

## Status
Accepted

## Context
[What situation made a decision necessary? What constraints existed — technical,
organizational, time? What alternatives were seriously considered and why were
they not chosen? Why was the status quo not acceptable?]

## Decision
[What was decided? State it clearly and directly in one or two sentences.]

## Consequences
[What becomes easier or better? What becomes harder or worse? What assumptions
does this create that future work must respect? What is explicitly out of scope
as a result of this decision?]
```

## Status values

- **Accepted** — the decision is in effect
- **Deprecated** — no longer in effect, but was correct at the time it was made
- **Superseded by ADR-XXXX** — replaced by a later decision

## Rules

- Write for someone who was not in the room and has no access to Slack history
- Context explains *why* a decision was needed, not what was decided — that belongs in Decision
- Consequences must include downsides honestly — an ADR with only upsides wasn't written carefully
- One decision per ADR — if two decisions were made, write two files
- Do not update accepted ADRs to change the decision — write a new ADR that supersedes the old one; the history of what was decided and why is itself valuable

## When to write an ADR

- Choosing between architectural approaches (REST vs GraphQL, monolith vs microservices)
- Selecting a technology with non-obvious trade-offs
- Establishing a pattern that all future code in an area should follow
- Deciding explicitly *not* to do something that was seriously considered
- Any decision that, if forgotten, would lead a future engineer to reverse it and cause problems
