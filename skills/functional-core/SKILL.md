---
name: functional-core
description: >-
  This skill should be used when applying the Functional Core / Imperative Shell
  architecture pattern. Triggers on "build a new feature", "design vertical slices",
  "separate pure logic from side effects", "improve testability", "functional core",
  or "refactor to functional core".
---

# Functional Core / Imperative Shell

This skill provides the architectural pattern for separating pure domain logic from side effects. Use it when building features with vertical slice architecture for maximum testability and clarity.

## When to Use This Skill

Activate when:
- Building a new feature from scratch
- Refactoring existing code to improve testability
- Designing vertical slices for a feature
- Separating business logic from I/O
- Reviewing code for architecture clarity

## Core Concepts

```
┌─────────────────────────────────────────────────┐
│                 IMPERATIVE SHELL                │
│  ┌─────────────────────────────────────────┐    │
│  │  HTTP handlers, DB calls, file I/O,     │    │
│  │  external APIs, logging, side effects   │    │
│  └─────────────────────────────────────────┘    │
│                       │                         │
│            orchestrates calls to                │
│                       ▼                         │
│  ┌─────────────────────────────────────────┐    │
│  │           FUNCTIONAL CORE               │    │
│  │                                         │    │
│  │  Pure domain logic. No side effects.    │    │
│  │  Inputs → Outputs. Trivial to test.     │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

### Functional Core

Pure domain logic with NO side effects:
- Accepts inputs, returns outputs
- Never touches databases or external systems
- Trivial to test in isolation
- Contains all business rules and calculations

### Imperative Shell

Handles real-world concerns:
- HTTP endpoints, persistence, third-party integrations
- Orchestrates calls to the functional core
- Contains ALL side effects
- More verbose because it handles real concerns

## Vertical Slice Structure

Organize code by feature, not by layer:

```
src/
├── main.ts              # Thin entrypoint
├── app.ts               # Wiring, DB setup, route config
├── shared/              # Shared infra: DB, errors
│   ├── db.ts
│   ├── error.ts
│   └── index.ts
└── features/            # Vertical slice directory
    ├── index.ts
    └── track_asset/
        ├── index.ts
        ├── handler.ts   # Imperative shell
        ├── model.ts     # Types and domain data
        ├── logic.ts     # Functional core (pure)
        └── logic.test.ts
```

**Each feature contains everything**: model, logic, handler. New developers see the entire flow without hunting through layers.

## Implementation Pattern

### Step 1: Define Models (model.ts)

```typescript
// Input/output types, domain data structures
export interface Location {
  lat: number;
  lon: number;
}

export type GeofenceStatus = 'inside' | 'outside';

export type Movement =
  | 'entered'
  | 'exited'
  | 'stayed_inside'
  | 'stayed_outside'
  | 'unknown';

export interface TrackInput {
  assetId: string;
  lat: number;
  lon: number;
}

export interface TrackOutput {
  assetId: string;
  movement: Movement;
}
```

### Step 2: Pure Logic (logic.ts)

```typescript
import { Location, GeofenceStatus, Movement } from './model';

// Pure function: location → status
export function checkGeofence(loc: Location): GeofenceStatus {
  const inBounds =
    loc.lat >= 40.0 && loc.lat <= 42.0 &&
    loc.lon >= -74.0 && loc.lon <= -72.0;
  return inBounds ? 'inside' : 'outside';
}

// Pure function: (old, new) → movement
export function compareStatus(
  old: GeofenceStatus | undefined,
  current: GeofenceStatus
): Movement {
  if (!old) return 'unknown';

  const transitions: Record<string, Movement> = {
    'outside→inside': 'entered',
    'inside→outside': 'exited',
    'inside→inside': 'stayed_inside',
    'outside→outside': 'stayed_outside',
  };

  return transitions[`${old}→${current}`] ?? 'unknown';
}
```

**No database, no HTTP, no side effects.** Just computation.

### Step 3: Trivial Tests (logic.test.ts)

```typescript
import { describe, it, expect } from 'vitest';
import { checkGeofence, compareStatus } from './logic';

describe('checkGeofence', () => {
  it('returns inside for valid coordinates', () => {
    expect(checkGeofence({ lat: 41.0, lon: -73.5 })).toBe('inside');
  });

  it('returns outside for invalid coordinates', () => {
    expect(checkGeofence({ lat: 50.0, lon: -80.0 })).toBe('outside');
  });
});

describe('compareStatus', () => {
  it('detects entry', () => {
    expect(compareStatus('outside', 'inside')).toBe('entered');
  });

  it('detects exit', () => {
    expect(compareStatus('inside', 'outside')).toBe('exited');
  });
});
```

### Step 4: Imperative Shell (handler.ts)

```typescript
import { Request, Response } from 'express';
import { db } from '../../shared/db';
import { TrackInput, TrackOutput, GeofenceStatus } from './model';
import { checkGeofence, compareStatus } from './logic';

export async function trackHandler(req: Request, res: Response) {
  try {
    const output = await processTrackRequest(req.body);
    res.json(output);
  } catch (error) {
    res.status(500).json({ error: String(error) });
  }
}

async function processTrackRequest(input: TrackInput): Promise<TrackOutput> {
  const { assetId, lat, lon } = input;

  // Call pure domain logic
  const newStatus = checkGeofence({ lat, lon });

  // Fetch from DB (side effect in shell)
  const oldStatus = await fetchOldStatus(assetId);

  // Call pure domain logic
  const movement = compareStatus(oldStatus, newStatus);

  // Persist to DB (side effect in shell)
  await saveStatus(assetId, newStatus);

  return { assetId, movement };
}

async function fetchOldStatus(
  assetId: string
): Promise<GeofenceStatus | undefined> {
  const result = await db.query(
    'SELECT last_status FROM asset_status WHERE asset_id = $1', [assetId]
  );
  return result.rows[0]?.last_status;
}

async function saveStatus(
  assetId: string,
  status: GeofenceStatus
): Promise<void> {
  await db.query(
    `INSERT INTO asset_status (asset_id, last_status, updated_at)
     VALUES ($1, $2, now())
     ON CONFLICT (asset_id) DO UPDATE
     SET last_status = $2, updated_at = now()`,
    [assetId, status]
  );
}
```

## Implementation Recipe

When building a new feature:

1. **Create feature folder**: `features/[feature_name]/`
2. **Define models** (model.ts): Types flow from domain understanding
3. **Write pure logic** (logic.ts): Business rules with no I/O
4. **Test the core** (logic.test.ts): Trivial unit tests for pure functions
5. **Build the shell** (handler.ts): Orchestrate I/O around pure logic
6. **Wire exports** (index.ts): Public API surface for cross-slice consumption
7. **Integration test**: End-to-end validation

See [Execution Discipline](#execution-discipline) below for detailed IN/OUT/DONE signals per step.

## Design Questions

Before implementation, ask:

1. **Can the business logic be made pure?**
   - Identify the core computation
   - Extract it from I/O concerns

2. **Can side effects be isolated in the shell?**
   - DB, HTTP, file I/O, logging → shell
   - Calculations, validations, transformations → core

3. **Is each vertical slice self-contained?**
   - All layers within one feature folder
   - Minimal cross-slice dependencies

## Benefits

| Aspect | Benefit |
|--------|---------|
| **Cohesion** | Domain logic in one place, side effects in another |
| **Testing** | Domain tests are trivial; integration tests verify flow |
| **Coupling** | Each slice is self-contained; changes rarely break others |
| **Clarity** | No "service" classes mixing rules + repositories |
| **Onboarding** | New devs see entire flow from HTTP to domain |

## Anti-Patterns to Avoid

❌ **Mixing I/O with logic**
```typescript
// BAD: DB call inside pure function
function validateOrder(order: Order) {
  const user = await db.getUser(order.userId); // Side effect!
  return user.credit >= order.total;
}
```

✅ **Pass data in, get data out**
```typescript
// GOOD: Pure function
function validateOrder(order: Order, userCredit: number): boolean {
  return userCredit >= order.total;
}
```

❌ **Layer-based organization**
```
src/
├── controllers/    # Hunt here for handler
├── services/       # Hunt here for logic
├── models/         # Hunt here for types
└── repositories/   # Hunt here for DB
```

✅ **Feature-based organization**
```
src/features/
└── order_processing/
    ├── model.ts      # All in one place
    ├── logic.ts
    ├── handler.ts
    └── logic.test.ts
```

## Language Agnostic

The pattern works in any language:

| Language | Core | Shell | Error Handling |
|----------|------|-------|----------------|
| TypeScript | Pure functions | Express handlers | try/catch, Result types |
| Rust | `logic.rs` | `handler.rs` | `Result<T, E>` |
| Python | Pure functions | FastAPI routes | returns tuples/dataclasses |
| Go | Pure functions | HTTP handlers | error returns |
| C#/F# | Pure functions | Controllers | Result types |

## Execution Discipline

Three disciplines for executing feature work within vertical slices.

### 1. Micro-Task Pipeline (IN/OUT/DONE)

Each step in the Implementation Recipe (above) is a self-contained micro-task. Complete one fully before starting the next. This table elaborates Recipe steps 2-7 with explicit entry criteria, outputs, and completion signals:

| Recipe Step | IN | OUT | DONE signal |
|-------------|-----|-----|-------------|
| 2. model.ts | PRD acceptance criteria, shared types | Exported input/output types | Compiles, no `any`, all domain concepts named |
| 3. logic.ts | model.ts types | Pure functions with typed signatures | All functions return typed results, zero I/O imports |
| 4. logic.test.ts | logic.ts, model.ts | Passing test suite | All code paths covered, edge cases explicit |
| 5. handler.ts | logic.ts, model.ts, infra adapters | Working endpoint/handler | End-to-end flow works via curl/manual test |
| 6. index.ts | All above | Public API surface | Only intended exports visible |
| 7. Integration | Running system | Feature accessible | Acceptance criteria verified |

Recipe Step 1 (create feature folder) is a prerequisite — create the folder before starting the pipeline.

**Discipline:**
- Each step's OUT becomes the next step's IN (pipeline, not parallel)
- If a step fails its DONE signal, fix it before proceeding
- Persist at natural completion points (git commit after each step is ideal, WIP commits acceptable)

### 2. Cross-Slice Boundaries

- Feature A must never import Feature B's internals (logic.ts, handler.ts)
- Cross-slice interaction via `index.ts` exports only (the published contract)
- Shared data between features → define in `shared/` module with its own model.ts
- If an agent needs to understand Feature B to modify Feature A, there is often a missing abstraction in `shared/`

### 3. Durable vs Regenerable

When working with AI-assisted development, know what persists across rewrites and what can be regenerated from specifications.

**Durable (keep across rewrites):**
- model.ts — typed contracts at boundaries, consumers depend on these
- Integration tests — verify behavior from outside ("does login work?")
- index.ts exports — public API surface that callers expect
- PRD / acceptance criteria — domain knowledge lives here, not in code

**Regenerable (can regenerate from types + specs + integration tests — always follow the rewrite protocol below):**
- logic.ts — pure function implementations (core domain rules, but reproducible given types and specs)
- handler.ts — infrastructure glue (may contain subtle infra concerns like auth checks — integration tests must cover these)
- Unit tests — tied to implementation details, rewritten alongside logic.ts
- Internal helpers — not exported, not consumed externally

**Rewrite protocol (mandatory before regenerating any artifact):**
1. Run integration tests — establish passing baseline
2. Regenerate the artifact from types, specs, and acceptance criteria
3. Run integration tests again — must still pass (behavior preserved)
   - **If tests fail:** the rewrite changed behavior, not just implementation — investigate before proceeding
4. Rewrite unit tests alongside regenerated logic

---

## Integration with Other Skills

- **prd-beads-slices**: Each bead slice follows this structure
- **code-review-typescript** / **code-review-python**: Reviews adherence to functional core principles
- **event-model**: Events flow through pure domain logic

## Quick Reference

```
Feature Slice Checklist:
□ model.ts   - Types and domain data structures
□ logic.ts   - Pure functions, no I/O
□ logic.test.ts - Unit tests for pure logic
□ handler.ts - Shell with all side effects
□ index.ts   - Feature exports

Pure Function Checklist:
□ No database calls
□ No HTTP requests
□ No file I/O
□ No logging with side effects
□ No global state mutation
□ Inputs → Outputs only

Shell Responsibility:
□ HTTP request/response
□ Database operations
□ External API calls
□ Logging and metrics
□ Orchestrating pure functions
```
