---
name: separate-concerns
description: Analyzes a function or file, classifies every piece of code as data, calculation, or effect, then produces a refactored version with pure business logic extracted into testable functions and effects pushed to the boundary. Use when code is hard to unit test without mocking infrastructure, when business logic is entangled with database or network calls, or when asked to make code more testable or functional.
---

# Separate Concerns

## The three categories

- **Data** — plain values (structs, records, numbers, strings). No behavior. Safe to log, serialize, compare, and pass anywhere.
- **Calculations** — pure functions. Same input always produces same output. No interaction with the outside world. Instantly testable with no setup.
- **Effects** — anything touching the outside world: database, network, file system, clock (`new Date()`), randomness, email, logging.

The discipline: keep these three categories separate. Push calculations inward. Push effects outward to a thin shell. The result is a codebase where business logic is trivially testable and effects are explicitly visible at the boundary.

This taxonomy comes from Eric Normand's *Grokking Simplicity*.

## Process

1. Read the target code
2. Annotate each meaningful line or block: **D** (data), **C** (calculation), **E** (effect)
3. Identify where calculations are buried inside effects — this is the problem to fix
4. Extract calculations into pure functions that take data and return data
5. Show the refactored version: thin effect shell calling the pure core
6. Show what the extracted function looks like as a unit test

## Output format

```
## Concern Separation Analysis: [function/file name]

### Current structure (annotated)
[code with D/C/E labels on significant lines]

### Problem
[Which calculations are entangled with which effects. What it costs: 
test requires [X infrastructure], bug in [Y logic] requires [Z setup] to reproduce]

### Refactored structure
[Pure core function(s) with signature]
[Thin effect shell]

### Unit test enabled by extraction
[Test for the pure core — no mocks, no DB, no network]
```

## Example

```typescript
// Before — mixed concerns, impossible to unit test without a real DB
async function processOrder(orderId: number) {
  const order = await db.orders.findById(orderId)     // E
  const discount = order.isVip ? 0.2 : 0              // C
  const total = order.subtotal * (1 - discount)        // C
  const tax = total * TAX_RATES[order.region]          // C
  await db.orders.update(orderId, { total, tax })      // E
  await emailService.sendReceipt(order.email, { total }) // E
}

// After — pure core is instantly testable
function computeOrderTotals(order: Order): { total: number; tax: number } { // C
  const discount = order.isVip ? 0.2 : 0
  const total = order.subtotal * (1 - discount)
  return { total, tax: total * TAX_RATES[order.region] }
}

async function processOrder(orderId: number) {         // thin effect shell
  const order = await db.orders.findById(orderId)      // E
  const totals = computeOrderTotals(order)              // C — no DB needed
  await db.orders.update(orderId, totals)               // E
  await emailService.sendReceipt(order.email, totals)   // E
}

// Unit test requires only a plain object
it('applies 20% discount for VIP orders', () => {
  const order = { isVip: true, subtotal: 100, region: 'US' }
  expect(computeOrderTotals(order).total).toBe(80)
})
```

## Scaled-up: functional core, imperative shell

When effects are complex, push the pattern further:
- The entire business logic lives in one pure function: `handleRequest(input: Data): Output`
- A single thin handler does all I/O and calls the core exactly once
- The core never reaches out — it only receives data and returns data
- Tests of the core require zero infrastructure
