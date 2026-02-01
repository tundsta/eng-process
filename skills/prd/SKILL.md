---
name: eng-process:prd
description: "Generate a Lean PRD (hypothesis-driven) for a new feature. Use when planning a feature, starting a new project, or when asked to create a PRD. Triggers on: create a prd, write prd for, plan this feature, requirements for, spec out."
---

# Lean PRD Generator

Create hypothesis-driven PRDs that are clear, actionable, and engineer-focused.

> **Note:** This produces a 6-section lean PRD focused on hypotheses + acceptance criteria. For full cross-functional PRDs with Goals, User Stories, Functional Requirements, etc., request "full PRD" mode.

---

## The Job

1. Receive a feature description from the user
2. Ask 2-3 clarifying questions (with lettered options)
3. Generate structured PRD
4. Save to `tasks/prd-[feature-name].md`

**Important:** Do NOT start implementing. Just create the PRD.

---

## Step 1: Clarifying Questions

Check `AGENTS.md` for project context first. Ask only where ambiguous:

```
1. What's the core problem?
   A. [option] B. [option] C. Other: ___

2. Scope?
   A. Validate idea (exploration)
   B. Ready to build (implementation)
```

Users respond "1A, 2B" for quick iteration.

---

## Step 2: Lean PRD Structure

| Section | When Required |
|---------|---------------|
| Introduction | Always |
| Event Model | Implementation mode |
| Hypotheses | Always (1+ hypotheses) |
| Parallel Workstreams | If parallelizable work exists |
| Non-Goals | Optional |
| Open Questions | Always |

---

## Section Definitions

### Introduction
Brief description of the feature and the problem it solves.

### Event Model
Map key interactions (2-5 rows, focus on primary flows):

```
ACTOR        │ COMMAND           │ EVENT              │ READ MODEL
─────────────┼───────────────────┼────────────────────┼─────────────
User         │ [action]          │ [past-tense fact]  │ [what user sees]
```

### Hypotheses
Each hypothesis frames an assumption to validate or implement:

```
When [target users] are trying to [accomplish goal]
They struggle with [obstacle]
We believe [solution] will [outcome]
We'll know we're right when [success metric]
```

**For implementation:** Add acceptance criteria to each hypothesis:

```markdown
### H-001: [Title]
When users are trying to [goal]
They struggle with [obstacle]
We believe [solution] will [outcome]
We'll know we're right when [metric]

**Acceptance Criteria:**
- [ ] Specific verifiable criterion
- [ ] Typecheck/lint passes
- [ ] **[UI only]** Verify in browser using dev-browser skill
```

Keep each hypothesis small—one focused session to implement.

### Parallel Workstreams
Analyze hypotheses for concurrent development. Include when parallelizable work exists (independent components, separate layers, etc.):

- **Producers block consumers** — DB/API before UI
- **Hard deps:** Cannot build without predecessor
- **Soft deps:** Can mock, integrate later

```markdown
| Stream | Hypotheses | Notes |
|--------|------------|-------|
| A (Data) | H-001 | Must complete first |
| B (UI) | H-002, H-003 | Can parallel after A |

**Dependencies:**
- H-001 → H-002, H-003 (Hard)
- H-002 ↔ H-003 (Independent)
```

### Non-Goals
What we're deliberately NOT building, even if users might expect it.

### Open Questions
Remaining unknowns needing clarification.

---

## Output

- **Format:** Markdown
- **Location:** `tasks/prd-[feature-name].md`

---

## Example: Exploration PRD

```markdown
# PRD: Task Priority System

## Introduction
Users struggle to identify which tasks need attention first.

## Hypotheses

### H-001: Priority reduces decision fatigue
When users are trying to manage multiple tasks
They struggle with identifying what needs attention first
We believe visual priority indicators will reduce decision fatigue
We'll know we're right when users complete high-priority tasks 30% faster

## Open Questions
- Do users want priority, or better sorting/filtering?
- What priority levels make sense (2, 3, 5)?
```

---

## Example: Implementation PRD

```markdown
# PRD: Task Priority System

## Introduction
Add priority levels (high/medium/low) to tasks with visual indicators and filtering.

## Event Model

ACTOR        │ COMMAND           │ EVENT              │ READ MODEL
─────────────┼───────────────────┼────────────────────┼─────────────
User         │ Set Priority      │ PrioritySet        │ Task Card (badge)
User         │ Filter by Priority│ FilterApplied      │ Filtered Task List

## Hypotheses

### H-001: Priority field persists across sessions
When developers need to store task priority
They struggle with data not persisting
We believe a priority column will enable persistence
We'll know we're right when priority survives page refresh

**Acceptance Criteria:**
- [ ] Add priority column: 'high' | 'medium' | 'low' (default 'medium')
- [ ] Migration runs successfully
- [ ] Typecheck passes

### H-002: Visual indicator enables quick scanning
When users are scanning their task list
They struggle with identifying priority at a glance
We believe colored badges will enable instant recognition
We'll know we're right when users can identify high-priority in <1 second

**Acceptance Criteria:**
- [ ] Colored badge on task card (red/yellow/gray)
- [ ] Visible without hover
- [ ] Typecheck passes
- [ ] Verify in browser using dev-browser skill

### H-003: Inline editing reduces friction
When users want to change priority
They struggle with multi-step edit flows
We believe inline selection will reduce friction
We'll know we're right when priority change takes <2 clicks

**Acceptance Criteria:**
- [ ] Priority dropdown in edit modal
- [ ] Saves on selection change
- [ ] Typecheck passes
- [ ] Verify in browser using dev-browser skill

## Parallel Workstreams

| Stream | Hypotheses | Notes |
|--------|------------|-------|
| A (Data) | H-001 | Must complete first |
| B (UI) | H-002, H-003 | Parallel after A |

**Dependencies:**
- H-001 → H-002, H-003 (Hard: schema required)
- H-002 ↔ H-003 (Independent components)

## Non-Goals
- Priority-based notifications
- Auto-priority from due dates

## Open Questions
- Should priority affect sort order within columns?
```

---

## Rationale & Explanation Guidelines

When generating PRDs, embed rationale to help engineers understand **why** not just **what**:

### 1. Section-Level Rationale
Start each major section with purpose:
```
**Rationale**: [Why this section/step matters in 1-2 sentences]
```

### 2. Task-Level "What" Explanations
Before technical tasks, define the concept:
```
**What**: [Brief explanation of the term/concept for someone unfamiliar]
```

### 3. Inline Comments in Code Examples
Add explanatory comments for non-obvious values:
```hcl
priority = 10  # Lower = higher priority (try this server first)
```

### 4. Glossary Table
End PRDs with a glossary of technical terms:
```
| Term | Meaning |
|------|---------|
| **TTL** | Time To Live — how long DNS resolvers cache the record |
```

### When to Apply
- Complex technical setups (infrastructure, integrations)
- New domains unfamiliar to the reader
- Multi-step configuration requiring context

---

## Checklist

Before saving:

- [ ] Asked clarifying questions
- [ ] Each hypothesis is testable with clear success metric
- [ ] Acceptance criteria added (implementation mode)
- [ ] Parallel workstreams analyzed (if parallelizable work exists)
- [ ] Saved to `tasks/prd-[feature-name].md`
- [ ] **Human approval**: User reviewed before execution
