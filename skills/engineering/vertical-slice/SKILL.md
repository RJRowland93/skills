---
name: vertical-slice
description: Decomposes a feature into ordered, independently-shippable vertical slices — each delivering user-visible value end-to-end with a concrete completion test. Prevents horizontal layer delivery and the "almost done" trap. Use when starting a new feature, breaking down a spec, planning a sprint, or when asked to decompose, slice, or sequence work.
---

# Vertical Slice

## What this produces

An ordered list of shippable increments where:
- Each slice is end-to-end: touches DB, API, and UI as needed
- Each slice delivers something a user can observe or do
- Slice 1 is a tracer bullet — thin through all layers — that surfaces integration problems immediately
- Each slice has a completion test written before its implementation is described

## Process

1. Identify the single most important user action — the simplest, most central thing a user will do with this feature
2. Trace it through all layers: minimal DB change, minimal API surface, minimal UI needed
3. That is Slice 1 — the tracer bullet. It must be shippable independently.
4. Each subsequent slice extends the feature, not a new layer
5. Write the completion test for each slice before describing implementation details

## Output format

```
## Feature: [name]

### Slice 1: [User can X]
**Completion test:** [specific observable condition — what you see, click, or receive that proves it works]
**DB:** [schema changes]
**API:** [endpoints]
**UI:** [components]

### Slice 2: [User can also Y]
**Completion test:** [...]
...

### Sequence rationale
[Why this order? What does each slice unblock?]
```

## Rules

- Slice 1 must ship and be useful on its own — no "this needs Slice 3 to be meaningful"
- Completion tests are observable and concrete: not "it works" but "the user sees a success message and the record appears in the list"
- Never list "build the DB layer" as a slice — that is a layer, not a slice
- If a slice takes more than a week, split it further
- Name slices by what the *user* can do, not by what the engineer builds

## The anti-pattern this prevents

```
❌ Horizontal delivery — nothing ships until week 6
Week 1-2: Design all 8 database tables
Week 3-4: Build all API endpoints
Week 5-6: Build all UI
Week 6:   Integrate everything → discover data model was wrong

✅ Vertical delivery — first slice ships week 1
Week 1: User can create an account (one table, one endpoint, one form)
        → Ship. Get feedback. Validate data model is correct.
Week 2: User can update their profile
Week 3: User can delete their account
        → Each week reveals integration problems early and cheaply
```
