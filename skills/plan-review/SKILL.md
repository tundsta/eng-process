---
name: plan-review
description: >-
  Structured plan review checklist to catch problems before implementation.
  This skill should be used when the user says "review my plan", "check this plan",
  "validate my approach", "check my implementation plan", "plan review",
  "deep review", "thorough review", "iterative review", "critique this approach",
  "find problems in my plan", "is this plan good", "what's wrong with this plan",
  "review before implementing", or similar requests for plan validation.
---

# Plan Review Skill

A structured review framework to catch problems before implementation. This skill provides a systematic evaluation of any implementation plan to identify gaps, over-engineering, and risks before writing code.

## When to Use This Skill

Activate this skill when the user:

- Says `/plan-review` or "plan review"
- Asks to "review my plan" or "check this plan"
- Says "validate my approach" or "check my implementation plan"
- Requests "review the plan before I start"
- Asks "is this plan good?" or "what's wrong with this plan?"
- Says "critique this approach" or "find problems in my plan"

## How This Skill Works

The plan review follows a structured 5-section framework:

1. **Triage** - Determine review depth based on complexity and risk
2. **Understanding** - Surface unknown unknowns and validate assumptions
3. **Simplicity** - Catch over-engineering before it happens
4. **Risk** - Identify what's expensive to get wrong
5. **Decision** - Force a clear commitment on next steps

Not every plan needs all sections. Triage first to match review depth to actual risk.

---

## Plan Review Framework

### Triage

**Why this matters:** Full reviews on trivial changes waste time. Shallow reviews on complex changes miss problems. Match depth to risk.

| Level | When to use | What to check |
|-------|-------------|---------------|
| **Minimal** | <50 lines, single file, no new dependencies | Simplicity only |
| **Partial** | Clear requirements, familiar patterns, reversible | Understanding + Simplicity |
| **Full** | Ambiguous requirements, new patterns, or critical paths | All sections |

**Early exit:** If requirements are uncertain, stop at Understanding and clarify before continuing. Planning against wrong assumptions wastes more time than asking clarifying questions.

**How to apply:**

1. Estimate the scope: How many files? How many lines? New dependencies?
2. Assess familiarity: Are the patterns established? Has this been done before?
3. Evaluate reversibility: Can this be easily undone if wrong?
4. Choose the appropriate level and proceed to the corresponding sections

---

### Understanding

**Why this matters:** The most expensive bugs come from solving the wrong problem correctly. This section forces articulation of potential gaps before committing to an approach.

**Questions to answer:**

#### 1. What would change the approach if discovered now?

Consider:
- Performance constraints (latency requirements, data volume)
- Existing conventions (how similar things are done in this codebase)
- Who else touches this code (other teams, automated systems)
- Edge cases not mentioned in requirements
- Integration points with other systems

If specific unknowns would change the plan, investigate them now.

#### 2. What assumptions exist about the input, environment, or user?

Plans fail when assumptions are wrong. Make them explicit:
- What format is the input? (Always that format? What if malformed?)
- What state is the system in when this runs? (Fresh? Mid-transaction? Recovery?)
- What does the user actually do? (vs. what they should do)
- What permissions/access are available?
- What is the deployment environment?

#### 3. If this plan were explained to the user, what follow-up questions would they ask?

This simulates the perspective shift of explaining the approach to someone with more context. Common follow-up questions:
- "What about [edge case]?"
- "How does this interact with [other feature]?"
- "What if [assumption] isn't true?"
- "Why not just [simpler alternative]?"

Anticipate those questions now rather than after implementation.

**Gate:** If any question surfaces real uncertainty, stop and clarify before proceeding. Confidence in a wrong plan is worse than admitting confusion.

---

### Simplicity

**Why this matters:** Complexity is easy to add and hard to remove. Most over-engineering happens because it feels productive in the moment. These questions create friction against unnecessary complexity.

**Questions to answer:**

#### 1. What is the minimum that works?

Not the elegant solution. Not the extensible solution. The smallest thing that satisfies the stated requirements.

Consider:
- Could an existing tool handle this? (Library, framework feature, CLI tool)
- Could configuration handle this? (Environment variable, feature flag)
- Could the solution use less code? (Inline vs. abstracted, simple vs. generic)

*Rationale:* Starting from minimum and adding is easier than starting complex and simplifying. This question establishes a baseline.

#### 2. Does the plan address requirements that were not explicitly stated?

List every requirement the plan addresses. For each one not explicitly stated by the user:
- **Justify it** - Is it truly necessary? (Security, obvious user expectation, regulatory)
- **Or remove it** - If it cannot be justified, it is scope creep

Common unstated requirements that sneak in:
- "Future-proofing" for hypothetical changes
- "Consistency" with patterns that do not apply here
- "Best practices" that add complexity without value
- "Nice to have" features disguised as requirements

*Rationale:* Unstated requirements are where scope creep hides. Making them explicit forces a decision rather than letting them sneak in.

#### 3. Does the plan add abstraction or configurability before it is needed?

Abstractions have costs:
- **Indirection** - More files to navigate, harder to trace
- **Cognitive load** - Must understand the abstraction to modify
- **Maintenance burden** - More code to update when requirements change

Abstractions are worth the cost when they solve a problem that actually exists. They are not worth it for problems that might exist someday.

Red flags:
- "We might need to swap this out later"
- "This makes it easier to add [feature not yet needed]"
- "This is how [other project] does it"
- Creating interfaces with only one implementation
- Config files for values that never change

*Rationale:* "We might need to swap this out later" is almost always wrong. Build for the current requirement; refactor when (if) the new requirement arrives.

---

### Risk

**Why this matters:** Not all mistakes cost the same. A bug in a logging utility is different from a bug in payment processing. This section identifies where caution is warranted and where "move fast" is fine.

**Questions to answer:**

#### 1. What is the blast radius if this is wrong?

If this fails or has bugs, what is affected?

| Blast Radius | Examples | Approach |
|--------------|----------|----------|
| **Tiny** | One function, internal tool, dev-only | Move fast, iterate |
| **Small** | One feature, easily noticed, quickly fixed | Reasonable caution |
| **Medium** | Multiple features, user-facing, needs deploy to fix | Thorough testing |
| **Large** | User data, billing, security, hard to detect | Extra review, staged rollout |
| **Critical** | Production stability, compliance, irreversible | Maximum caution |

*Rationale:* Small blast radius favors speed and iteration. Large blast radius favors caution and review.

#### 2. What is painful to change later if requirements shift?

Categorize the decisions:

**Easily reversed (decide quickly):**
- Variable/function names
- Internal implementation details
- Code organization within a file
- Comments and documentation

**Moderately reversible (some thought):**
- File/module organization
- Internal APIs between components
- Test structure

**Expensive to change (more scrutiny):**
- Database schemas
- Public APIs (external or internal contracts)
- Core abstractions that other code builds on
- Data formats in storage or transit
- Security models

*Rationale:* Reversible decisions can be made quickly. Irreversible decisions deserve more scrutiny. Most decisions are more reversible than they feel.

#### 3. Is "do nothing" or "do less" acceptable?

Sometimes the right answer is to not build the thing, or to build a smaller version.

Questions to consider:
- Is the problem real or hypothetical?
- How often does this actually happen?
- What is the cost of the current state vs. the cost of building this?
- Could 80% of the problem be solved with 20% of the effort?
- Is there a manual workaround that is acceptable for now?

*Rationale:* The best code is code that was never written. This question counteracts the bias toward action.

---

### Decision

**Why this matters:** A review without a clear output is just thinking out loud. Force a commitment.

**Choose one:**

| Decision | When to use | Action |
|----------|-------------|--------|
| **Proceed** | No significant concerns | Start implementation |
| **Proceed with caveats** | Minor concerns that do not change the approach | Note them: ___ then proceed |
| **Revise** | Concerns that would change the approach | Rework the plan before implementing |
| **Ask** | Uncertainty that blocks progress | Clarify with user: ___ |

**Distinguishing caveats from revision:**
- **Caveat**: Something to keep in mind or document, but does not alter the plan
  - Example: "Should add error handling for edge case X"
  - Example: "Will need to update docs after"
- **Revision**: Changes *what* is being built or *how* it is being built
  - Example: "Need different data structure for performance"
  - Example: "Should use existing service instead of building new"

---

## Quick Reference

A compressed version of the framework for when the rationale is already internalized:

### Triage
- **Minimal** (<50 lines, single file, no new deps): Simplicity only
- **Partial** (clear requirements, familiar, reversible): Understanding + Simplicity
- **Full** (ambiguous, new patterns, critical): All sections

### Understanding
- What would change the approach if discovered now?
- What assumptions exist about the input/environment/user?
- What follow-up questions would the user ask?

### Simplicity
- What is the minimum that works? (Existing tool? Config? Less code?)
- Does the plan address unstated requirements? (Flag each, justify or remove)
- Is abstraction being added before it is needed?

### Risk
- What is the blast radius if this is wrong?
- What is painful to change later?
- Is "do nothing" or "do less" acceptable?

### Decision
- **Proceed** - No concerns
- **Proceed with caveats** - Minor concerns, noting: ___
- **Revise** - Concerns that change the approach
- **Ask** - Need clarification: ___

### Iterative Mode
- Triggered by: "deep review", "thorough review", "iterative review", or Full triage + plan spans 3+ systems (each independent service, database, or external API = 1; see Iterative Mode for counting rules), or involves irreversible changes to production data
- Re-apply the same framework sections across multiple passes
- Each pass reviews previous answers and challenges whether they still hold
- Ask the user between passes whether to continue or stop
- Early terminate (after Pass 2 minimum) when 0 new concerns found
- Output convergence assessment instead of standard Decision

---

## Usage Examples

### Example 1: Simple Bug Fix

**User:** "Review my plan to fix the null pointer exception in the login handler"

**Review:**
```
TRIAGE: Minimal (single file, clear bug, easily reversible)

SIMPLICITY:
- Minimum that works: Add null check before accessing user object
- Unstated requirements: None identified
- Premature abstraction: No

DECISION: Proceed
```

### Example 2: New Feature

**User:** "Review my plan to add user notification preferences"

**Review:**
```
TRIAGE: Full (new feature, touches multiple files, affects user data)

UNDERSTANDING:
- Would change approach: Need to know if this integrates with existing
  notification service or builds new one
- Assumptions: Assuming email-only notifications, but should confirm
- User questions: "What notification channels?" "How does this affect
  existing users?"

DECISION: Ask - Need clarification on notification channels and migration
strategy for existing users before proceeding
```

### Example 3: Refactoring

**User:** "Review my plan to refactor the payment processing module"

**Review:**
```
TRIAGE: Full (critical path, large blast radius)

UNDERSTANDING:
- Would change approach: Need to understand current transaction volume
  and latency requirements
- Assumptions: Assuming can do incremental migration, should verify
- User questions: "What's the rollback plan?" "How do we verify correctness?"

SIMPLICITY:
- Minimum: Could the worst parts be improved without a full refactor?
- Unstated requirements: Adding "better testability" - justified for payment code
- Premature abstraction: Proposed generic payment adapter seems premature
  with only one payment provider

RISK:
- Blast radius: Critical (payment processing)
- Painful to change: Database schema changes, API contracts with providers
- Do less: Could address specific pain points without full rewrite

DECISION: Revise - Scope down to specific improvements rather than full
refactor. Propose incremental approach with rollback capability at each step.
```

---

## Iterative Mode

For complex or high-risk plans, apply the existing 5-section framework **multiple times** instead of once. Each pass re-applies the same sections (Triage → Understanding → Simplicity → Risk → Decision) building on findings from previous passes.

The key difference between passes is not the questions — the questions are the same. The difference is that each subsequent pass reviews previous answers and challenges whether they still hold given what has been learned. Assumptions accepted in Pass 1 may be questioned in Pass 3 after new concerns have surfaced.

### When to Activate

- User explicitly requests "thorough review", "deep review", or "iterative review"
- Triage level is **Full** AND the plan spans 3+ distinct services, databases, or external integrations, or involves irreversible changes to production data. Counting rule: each independently deployable service, each separate database, and each external API counts as one system. Two tables in the same database count as one. Two endpoints on the same API count as one.

### How It Works

| Pass | Apply | Focus shift |
|------|-------|-------------|
| 1 | Full framework (all 5 sections) | First reading — surface obvious gaps, assumptions, complexity, risks |
| 2 | Understanding + Simplicity | Re-examine previous answers — what did Pass 1 miss? What assumptions survived unchallenged? |
| 3 | Simplicity + Risk | Re-examine Pass 1-2 solutions — are the proposed fixes themselves over-engineered? Do they introduce new risks? |
| 4 | Risk + Decision | Re-examine the full risk picture after Pass 1-3 changes — has the blast radius shifted? Are new risks introduced by the fixes? |
| 5 | Convergence assessment | Produce the convergence assessment incorporating all previous findings (see format below) |

### Iterative Workflow

1. Run Pass 1: apply all 5 framework sections, present findings
2. Ask the user: "Address these findings and proceed to the next pass, or stop here?"
3. If the user indicates changes will be made, wait for confirmation that changes are complete before proceeding
4. Record user decisions for each finding:
   - **fixed**: The concern was addressed and resolved
   - **deferred**: The concern is valid but will be handled later (with rationale)
   - **accepted**: The concern is acknowledged as a known risk or intentional trade-off (with rationale)
5. Run Pass 2 with narrowed focus, incorporating user responses
6. Repeat steps 2-5 through Pass 5
7. Output convergence assessment

**Early termination:** If a pass surfaces 0 new concerns and all previous concerns are fixed, deferred, or accepted, skip remaining passes and output the convergence assessment. Early termination is not permitted before Pass 2 — at least two passes must complete to establish a trend.

### Convergence Assessment

The convergence assessment **replaces** the standard Decision section output. After the final pass:

```markdown
### Plan Review Convergence
- Passes completed: 5 (or fewer if early termination)
- Concerns per pass: [3, 2, 1, 0, 0]
- Status: CONVERGED | NOT CONVERGED
- Fixed: [count]
- Deferred: [list with rationale]
- Accepted: [list with rationale]
- Decision: Proceed | Proceed with caveats | Revise | Ask
```

**CONVERGED**: Final pass found 0 new concerns not identified in previous passes.
**NOT CONVERGED**: Final pass found new concerns — plan needs more work before implementation.

---

## Keywords for Activation

This skill activates on:

**Commands:**
- /plan-review
- /review-plan

**Phrases:**
- "review my plan"
- "check this plan"
- "validate my approach"
- "check my implementation plan"
- "review the plan"
- "is this plan good"
- "what's wrong with this plan"
- "critique this approach"
- "find problems in my plan"
- "plan review"
- "review before implementing"
- "deep review"
- "thorough review"
- "iterative review"

**Negative scope (do NOT activate):**
- General code review requests (use code-review-typescript or code-review-python skill)
- Architecture discussions without a specific plan
- Brainstorming sessions
- Requirements gathering
