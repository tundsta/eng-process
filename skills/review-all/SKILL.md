---
name: review-all
description: >-
  Orchestrator that spawns parallel review Tasks for comprehensive code review.
  This skill should be used when the user asks for "review all", "full review",
  "comprehensive review", "run all reviewers", "deep review", "thorough review",
  "iterative review", or needs systematic multi-dimensional code review
  across security, performance, data integrity, and language-specific quality.
---

# Review All Orchestrator

Spawns parallel review Tasks for comprehensive code review. Detects languages and relevant review dimensions, then aggregates findings by severity.

## Orchestration Logic

### Step 1: Analyze Scope

Determine what's being reviewed:
- **Files changed**: `git diff --name-only` or explicit file list from user
- **Languages present**: Detect TypeScript (.ts/.tsx), Python (.py), etc.
- **Data layer touched**: Check for migrations, schema files, SQL, ORM models

### Step 2: Select Reviewers

**Always spawn (cross-cutting):**
- `security-review` - Input validation, auth, secrets, dependencies
- `performance-review` - Algorithmic complexity, database queries, memory, concurrency

**Language-specific (spawn based on detection):**
- TypeScript detected → `code-review-typescript`
- Python detected → `code-review-python`

**Conditional (spawn if data layer changes detected):**
- Migrations, schema files, SQL, or ORM changes → `data-review`

**Detection patterns for data layer:**
```
migrations/*, **/migration*, *.sql, schema.*, prisma/schema.prisma,
drizzle/*, **/models/*, **/entities/*, alembic/*
```

### Step 3: Spawn Parallel Tasks

Use the Task tool to run each reviewer in parallel. Each Task should:
1. Load the appropriate skill
2. Review the files in scope
3. Return structured findings with severity levels

**Task Prompt Template:**
```
Load the skill `<reviewer-name>` and review the following files:
<file list>

Context: <any relevant context from user>

Return findings in the standard output format with severity levels
(🔴 Critical, 🟡 Important, 🟢 Minor).
```

### Step 4: Aggregate Results

Collect all Task results and merge into a unified report organized by severity:

```markdown
## Comprehensive Review Summary

**Reviewers Run:** [list of skills that ran]
**Files Reviewed:** [count and list]

### 🔴 Critical Issues (X total)
[All critical findings from all reviewers, grouped by reviewer]

### 🟡 Important Issues (Y total)
[All important findings from all reviewers, grouped by reviewer]

### 🟢 Minor Issues (Z total)
[All minor findings from all reviewers, grouped by reviewer]

### Reviewer Summaries

#### security-review
[Overall posture, risk level, key findings]

#### performance-review
[Overall posture, risk level, key findings]

#### code-review-<language>
[Overall assessment, quality score, key findings]

#### data-review (if applicable)
[Overall posture, risk level, key findings]
```

---

## Example Invocation

**User says:** "review all the changes in this PR"

**Orchestrator:**
1. Runs `git diff --name-only origin/main` to get changed files
2. Detects: 3 TypeScript files, 1 migration file
3. Spawns 4 parallel Tasks:
   - Task 1: `security-review` on all files
   - Task 2: `performance-review` on all files
   - Task 3: `code-review-typescript` on .ts/.tsx files
   - Task 4: `data-review` on migration file
4. Waits for all Tasks to complete
5. Aggregates findings: 2 Critical (security), 3 Important (perf, typescript), 5 Minor
6. Returns unified report

---

## Reviewer Reference

| Skill | Focus | Always Run? |
|-------|-------|-------------|
| `security-review` | Input validation, auth, secrets, deps | ✅ Yes |
| `performance-review` | Complexity, DB queries, memory, concurrency | ✅ Yes |
| `code-review-typescript` | Functional patterns, types, TS-specific | TypeScript files present |
| `code-review-python` | Functional patterns, Python-specific | Python files present |
| `data-review` | Migrations, integrity, privacy, transactions | Data layer changes |

---

## Dual Strategy: Orchestrated vs Manual

This skill provides **orchestrated mode** for comprehensive review. Individual skills remain available for **manual invocation**:

**Orchestrated (this skill):**
```
"review all" → Spawns all relevant reviewers in parallel
```

**Manual (individual skills):**
```
"security review this file" → security-review only
"check performance of this query" → performance-review only
"review this TypeScript code" → code-review-typescript only
```

Both approaches are valid. Use orchestrated mode for:
- Pre-merge comprehensive review
- New feature assessment
- Periodic codebase health checks

Use manual mode for:
- Targeted analysis of specific concerns
- Iterative review during development
- Quick checks before commits

---

## Iterative Mode (Rule of Five)

When user requests "deep review", "thorough review", or "iterative review", run **5 passes** instead of 1. Each pass uses the same reviewer set (same selection logic as standard mode) but with escalating scope constraints. Each pass **widens scope cumulatively** — reviewers look for everything from previous pass categories plus new ones. (Scope categories carry forward; individual findings do not transfer automatically between fresh Task invocations.)

### Pass Definitions

| Pass | Scope | Report on | Do NOT report on |
|------|-------|-----------|------------------|
| 1 | Narrow | Bugs, syntax errors, logic flaws, type errors | Style, naming, architecture, module boundaries |
| 2 | Mixed-narrow | All of Pass 1 + SRP violations, error handling gaps, naming clarity, edge cases | Architecture, cross-file coupling, system design |
| 3 | Mixed-broad | All of Pass 1-2 + coupling between modules, test coverage gaps, API contract consistency, duplication | System-level architecture, performance at scale |
| 4 | Broad | All of Pass 1-3 + architecture alignment, layer violations, integration points, performance at scale | Nothing excluded — full scope |
| 5 | Convergence | Confirm previous findings are addressed, flag anything remaining | Nothing excluded — verify completeness |

### Scope Constraint Mechanism

Each pass uses the same parallel Task spawning mechanism as standard mode (Step 3), with a scope constraint prepended to each reviewer's prompt:

**Pass 1:**
```
SCOPE CONSTRAINT: This is a narrow pass (1 of 5). Only report bugs, syntax errors, logic flaws, and type errors. Do NOT report on style, naming, architecture, or module boundaries. Focus on "does this code work correctly?" not "is this code well-designed?"
```

**Pass 2:** Focus on "is each piece doing the right job?" not "how do the pieces fit together?"
```
SCOPE CONSTRAINT: This is a mixed-narrow pass (2 of 5). Report on everything from Pass 1 plus: SRP violations, error handling gaps, naming clarity, and missing edge cases. Do NOT yet report on cross-file coupling, architecture, or system design.
```

**Pass 3:** Focus on "do the pieces fit together well?" not "does the system work at scale?"
```
SCOPE CONSTRAINT: This is a mixed-broad pass (3 of 5). Report on everything from Passes 1-2 plus: coupling between modules, test coverage gaps, API contract consistency, and code duplication. Do NOT yet report on system-level architecture or performance at scale.
```

**Pass 4:**
```
SCOPE CONSTRAINT: This is a broad pass (4 of 5). Report on all concerns: correctness, design, coupling, architecture alignment, layer violations, integration points, and performance at scale. Nothing is excluded.
```

**Pass 5:**
```
SCOPE CONSTRAINT: This is the convergence pass (5 of 5). Review the full codebase against all previous findings. Confirm which issues have been addressed. Flag anything remaining or newly discovered. Do not re-report issues the user explicitly accepted or deferred.
```

### Iterative Workflow

1. Run Pass 1 with all selected reviewers
2. Present findings to user
3. Ask the user: "Address these findings and proceed to the next pass, or stop here?"
4. If the user indicates they will fix issues, wait for confirmation that changes are complete before proceeding
5. Record user decisions for each finding: **fixed**, **deferred**, or **accepted**
6. Run next pass with expanded scope
7. Repeat steps 2-6 through Pass 5
8. Output convergence report

**Pass 5 context:** For Pass 5 (convergence), append a summary of all open and deferred findings from previous passes to each reviewer's prompt so they can verify resolution.

**State tracking:** Maintain a running tally of findings per pass in the conversation context. After each pass, categorize findings as: new, fixed, still-open, deferred, or accepted. This data feeds the convergence report.

**Early termination:** If a pass finds 0 new issues and all previous issues are fixed, deferred, or accepted, skip remaining passes and output the convergence report immediately. Early termination is not permitted before Pass 2 — at least two passes must complete to establish a trend.

### Convergence Report

After the final pass, output:

```markdown
### Convergence Report
- Passes completed: 5 (or fewer if early termination)
- Issues per pass: [12, 8, 3, 1, 0]
- Status: CONVERGED | NOT CONVERGED
- Fixed: [count]
- Deferred: [list with rationale]
- Accepted: [list with rationale]
```

**CONVERGED**: Final pass found 0 new issues not identified in previous passes.
**NOT CONVERGED**: Final pass found new issues — consider additional review.

---

## Output Severity Definitions (Unified)

All reviewers use consistent severity levels:

- **🔴 Critical:** Must fix before merge. Security vulnerabilities, data loss risk, broken functionality, incorrect business logic, compliance violations
- **🟡 Important:** Should fix. Performance issues, maintainability problems, missing constraints, potential correctness risks
- **🟢 Minor:** Consider fixing. Style, naming, documentation, micro-optimizations, best practice deviations
