---
name: characterize
description: Writes characterization tests that snapshot the current behavior of existing code before it is refactored or changed. Captures edge cases, null handling, and undocumented behaviors so any accidental behavioral change immediately breaks a test. Use before any refactor, before modifying legacy code, or when asked to write tests for code you didn't write and don't fully understand yet.
---

# Characterize

## What this does

Produces tests that document what code *currently does* — not what it *should* do. These are a safety net, not a spec. They make behavioral regressions immediately visible during a refactor.

The term and technique come from Michael Feathers' *Working Effectively with Legacy Code*.

## Process

1. Read the target function(s) carefully
2. Identify every distinct behavior: happy path, edge cases, null/undefined inputs, boundary values, error handling
3. For each: write a test that names the behavior explicitly, including surprising or questionable ones
4. Flag behaviors that look wrong with a comment — but still capture them; fixing them is a separate commit
5. Run the tests against the current code and confirm they all pass *before* any changes are made

## Output format

```typescript
describe('[FunctionName] (characterization)', () => {
  it('[describes current behavior precisely]', () => {
    expect(fn(input)).toBe(expectedOutput)
  })

  // Surprising behaviors get a flag comment but are still captured
  it('returns null for empty string — current behavior, may want to revisit', () => {
    expect(fn('')).toBeNull()
  })
})
```

## Coverage checklist

- [ ] Happy path with typical, representative input
- [ ] Empty / zero / null / undefined inputs
- [ ] Boundary values (first item, last item, maximum length, off-by-one)
- [ ] Error conditions — what does it throw? what does it return on failure?
- [ ] Any input that produces output that surprised you while reading the code

## Critical rules

- All characterization tests must pass against the *current* code before touching anything
- Do not "correct" the behavior in the test — capture what is, not what should be
- After the refactor, every characterization test must still pass
- If you intentionally change behavior, update the test and explain why in the commit message
- These live alongside normal tests; they are not a replacement for spec tests

## One dimension at a time

After writing characterization tests, make changes in separate commits:
1. Structural changes (rename, move, reorganize) — behavior unchanged, all tests still pass
2. Behavioral changes (fix the bug, change the output) — tests updated to reflect intent

Never mix structural and behavioral changes in one commit.
