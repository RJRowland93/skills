---
name: shift-left
description: Audits a feature spec, ticket, or PR for auth, security, and performance implications before implementation begins. Surfaces questions that reshape the design when asked early but cause expensive rework or incidents when discovered late. Use before estimating a feature, before starting implementation, when reviewing a spec or ticket for completeness, or when asked to review a feature for security or performance concerns.
---

# Shift Left

## Why this matters

Auth, security, and performance requirements discovered during implementation can double or triple scope. Discovered after shipping, they become incidents. Asked before a line is written, they take 15 minutes and occasionally change the architecture entirely. The cost of asking is always low; the cost of not asking is sometimes catastrophic.

## Process

1. Read the feature spec, ticket, PR description, or relevant code
2. Work through each checklist section
3. For each question: answer it if the spec makes the answer clear; flag it as "needs answer before implementation" if not
4. Produce a prioritized output separating blockers from risks from considerations

## Checklist

### Authentication & Authorization
- Who can call this endpoint or use this feature? (authenticated users only? specific roles? public?)
- Can users access or modify each other's data through this feature?
- Are there permission tiers (admin vs standard user vs read-only)?
- Does this feature expose any data that some roles should not see?
- What happens when an unauthenticated or unauthorized request arrives — is the failure visible or silent?

### Security
- What inputs does this accept? Are any used in DB queries, file paths, shell commands, or HTML output?
- Does this feature involve file uploads, URL fetching, or redirects? (SSRF, path traversal, open redirect)
- Does any response expose internal IDs, implementation details, or fields users shouldn't see?
- What is the worst-case outcome if this endpoint is called 1000 times per minute by a malicious actor?
- Are there rate limits, idempotency requirements, or replay attack surfaces?

### Performance
- What is the expected read/write ratio for the core operation?
- What is the expected row count / data volume in 2 years, not today?
- Does any query touch a table that will have millions of rows without an appropriate index?
- Is there a loop that could hide an N+1 query? (fetching a list, then fetching related data per item)
- Does this add meaningful work to a hot path — login, feed load, checkout, API health check?
- Does this need to be synchronous and real-time, or is async / eventual consistency acceptable?

### Data Model
- Does this require storing new state? Will history ("what was true at time T?") ever be needed?
- Does this require a schema migration? Can it run safely under concurrent production traffic?
- Is there a risk of data loss or irreversibility if this is deployed and rolled back?

## Output format

```
## Shift-Left Review: [Feature Name]

### Blockers — must answer before implementation starts
[Questions whose answer changes the design]

### Risks — must answer before shipping
[Questions whose answer affects correctness or safety]

### Considerations — good to have before merging
[Questions that affect performance, future flexibility, or operational behavior]

### Already addressed
[Things the spec handles well — worth noting so they're not re-raised in review]
```
