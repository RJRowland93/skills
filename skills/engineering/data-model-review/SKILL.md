---
name: data-model-review
description: Audits TypeScript types and SQL schemas for domain modeling problems: anemic entities, primitive obsession, boolean flag hell, missing database constraints, and mutable state where an event log is needed. Produces a structured report with specific fixes. Use when reviewing data models, entity types, SQL schemas, database migrations, or when asked to review how data is structured.
---

# Data Model Review

## What this reviews

Five problem categories, roughly in order of blast radius:

1. **Anemic domain model** — entities are bags of data with public fields and no constraints; logic is scattered across service classes; invalid combinations are representable
2. **Primitive obsession** — domain IDs, validated types, or enums represented as raw `number` or `string`; transposing arguments compiles silently
3. **Boolean flag hell** — multiple booleans where only some combinations are valid; `2^n` states representable, only a handful are meaningful
4. **Missing constraints** — SQL tables without `NOT NULL`, `CHECK`, `UNIQUE`, or foreign keys where domain rules require them
5. **Mutable state masking history** — `updated_at` timestamps and overwritten status columns where "what was true at time T?" will eventually be asked

## Process

1. Read the target files — entity types, SQL schema, migration files
2. For each problem found: name the category, quote the exact code, explain the consequence, show the corrected version
3. Prioritize by blast radius: data model mistakes compound; a wrong column requires a migration; a misunderstood entity relationship can invalidate months of work

## Output format

```
## Data Model Review: [filename or scope]

### Critical — will require migration or data loss to fix later
[findings]

### Significant — invalid states are currently representable
[findings]

### Minor — naming, magic numbers, missing names
[findings]

### Summary
X issues. Top priority: [most expensive thing to fix later]
```

## Patterns to apply

**Boolean flags → discriminated union:**
```typescript
// Before: 8 combinations, 3 valid
interface FetchState {
  isLoading: boolean
  isError: boolean
  isSuccess: boolean
}

// After: only valid states are representable
type FetchState =
  | { status: 'loading' }
  | { status: 'error'; error: Error }
  | { status: 'success'; data: User }
```

**SQL boolean flags → enum with CHECK constraints:**
```sql
-- Before: allows is_active=true AND is_suspended=true simultaneously
CREATE TABLE users (
  is_active    BOOLEAN NOT NULL DEFAULT false,
  is_suspended BOOLEAN NOT NULL DEFAULT false
);

-- After: impossible states eliminated at the DB level
CREATE TYPE user_status AS ENUM ('pending_verification', 'active', 'suspended');
CREATE TABLE users (
  status       user_status NOT NULL DEFAULT 'pending_verification',
  activated_at TIMESTAMPTZ,
  suspended_at TIMESTAMPTZ,
  CONSTRAINT active_has_timestamp
    CHECK (status != 'active' OR activated_at IS NOT NULL)
);
```

**Raw IDs → branded types:**
```typescript
// Before: transposing userId and postId compiles fine
function assignPost(postId: number, userId: number) { ... }

// After: transposition is a compile error
type PostId = number & { readonly _brand: 'PostId' }
type UserId = number & { readonly _brand: 'UserId' }
function assignPost(postId: PostId, userId: UserId) { ... }
```

**Mutable state → flag for event log when history will be needed:**
```sql
-- Flag: this table has no audit trail.
-- "What was the order status at 2pm yesterday?" is permanently unanswerable.
-- If compliance, debugging, or customer support will ever need history,
-- an order_events append-only table should be added now.
```
