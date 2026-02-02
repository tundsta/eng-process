---
name: review-all
description: >-
  Orchestrator that spawns parallel review Tasks for comprehensive code review.
  Use when user asks to "review all", "full review", "comprehensive review",
  "run all reviewers", or needs systematic multi-dimensional code review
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

## Output Severity Definitions (Unified)

All reviewers use consistent severity levels:

- **🔴 Critical:** Must fix before merge. Security vulnerabilities, data loss risk, broken functionality, incorrect business logic, compliance violations
- **🟡 Important:** Should fix. Performance issues, maintainability problems, missing constraints, potential correctness risks
- **🟢 Minor:** Consider fixing. Style, naming, documentation, micro-optimizations, best practice deviations
