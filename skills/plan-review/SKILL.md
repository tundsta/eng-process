---
name: eng-process:plan-review
description: Structured plan review checklist to catch problems before implementation. Guides through triage, understanding, simplicity, and risk assessment with clear decision outcomes. Use when user says /plan-review, review my plan, check this plan, review the plan, plan review, validate my approach, check my implementation plan, or similar requests for plan validation.
---

# Plan Review Skill

A structured review framework to catch problems before implementation. This skill guides you through a systematic evaluation of any implementation plan to identify gaps, over-engineering, and risks before writing code.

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

**Early exit:** If you're uncertain about requirements, stop at Understanding and ask before continuing. Planning against wrong assumptions wastes more time than asking "dumb" questions.

**How to apply:**

1. Estimate the scope: How many files? How many lines? New dependencies?
2. Assess familiarity: Have you done this before? Are patterns established?
3. Evaluate reversibility: Can this be easily undone if wrong?
4. Choose your level and proceed to the appropriate sections

---

### Understanding

**Why this matters:** The most expensive bugs come from solving the wrong problem correctly. This section forces you to articulate what you might be missing before you're committed to an approach.

**Questions to answer:**

#### 1. What would change my approach if I learned it?

Think about:
- Performance constraints (latency requirements, data volume)
- Existing conventions (how similar things are done in this codebase)
- Who else touches this code (other teams, automated systems)
- Edge cases the user hasn't mentioned
- Integration points with other systems

If you can name specific things that would change your plan, you should probably find out about them now.

#### 2. What am I taking for granted about the input, environment, or user?

Plans fail when assumptions are wrong. Make yours explicit:
- What format is the input? (Always that format? What if malformed?)
- What state is the system in when this runs? (Fresh? Mid-transaction? Recovery?)
- What does the user actually do? (vs. what they should do)
- What permissions/access are available?
- What's the deployment environment?

#### 3. If I explained this plan to the user, what follow-up questions would they ask?

This simulates the perspective shift of explaining your approach to someone with more context. Common follow-up questions:
- "What about [edge case]?"
- "How does this interact with [other feature]?"
- "What if [assumption] isn't true?"
- "Why not just [simpler alternative]?"

If you can anticipate their questions, ask them now rather than after implementation.

**Gate:** If any question surfaces real uncertainty, stop and clarify before proceeding. Confidence in a wrong plan is worse than admitting confusion.

---

### Simplicity

**Why this matters:** Complexity is easy to add and hard to remove. Most over-engineering happens because it feels productive in the moment. These questions create friction against unnecessary complexity.

**Questions to answer:**

#### 1. What's the minimum that works?

Not the elegant solution. Not the extensible solution. The smallest thing that satisfies the stated requirements.

Consider:
- Could an existing tool do this? (Library, framework feature, CLI tool)
- Could configuration do this? (Environment variable, feature flag)
- Could I write less code? (Inline vs. abstracted, simple vs. generic)

*Rationale:* Starting from minimum and adding is easier than starting complex and simplifying. This question establishes a baseline.

#### 2. Am I addressing requirements that weren't explicitly stated?

List every requirement your plan addresses. For each one not explicitly stated by the user:
- **Justify it** - Is it truly necessary? (Security, obvious user expectation, regulatory)
- **Or remove it** - If you can't justify it, it's scope creep

Common unstated requirements that sneak in:
- "Future-proofing" for hypothetical changes
- "Consistency" with patterns that don't apply here
- "Best practices" that add complexity without value
- "Nice to have" features disguised as requirements

*Rationale:* Unstated requirements are where scope creep hides. Making them explicit forces a decision rather than letting them sneak in.

#### 3. Am I adding abstraction or configurability before it's needed?

Abstractions have costs:
- **Indirection** - More files to navigate, harder to trace
- **Cognitive load** - Must understand the abstraction to modify
- **Maintenance burden** - More code to update when requirements change

They're worth it when they solve a problem you actually have. They're not worth it for problems you might have someday.

Red flags:
- "We might need to swap this out later"
- "This makes it easier to add [feature we don't need yet]"
- "This is how [other project] does it"
- Creating interfaces with only one implementation
- Config files for values that never change

*Rationale:* "We might need to swap this out later" is almost always wrong. Build for the current requirement; refactor when (if) the new requirement arrives.

---

### Risk

**Why this matters:** Not all mistakes cost the same. A bug in a logging utility is different from a bug in payment processing. This section identifies where caution is warranted and where "move fast" is fine.

**Questions to answer:**

#### 1. What's the blast radius if this is wrong?

If this fails or has bugs, what's affected?

| Blast Radius | Examples | Approach |
|--------------|----------|----------|
| **Tiny** | One function, internal tool, dev-only | Move fast, iterate |
| **Small** | One feature, easily noticed, quickly fixed | Reasonable caution |
| **Medium** | Multiple features, user-facing, needs deploy to fix | Thorough testing |
| **Large** | User data, billing, security, hard to detect | Extra review, staged rollout |
| **Critical** | Production stability, compliance, irreversible | Maximum caution |

*Rationale:* Small blast radius → bias toward speed and iteration. Large blast radius → bias toward caution and review.

#### 2. What's painful to change later if requirements shift?

Categorize your decisions:

**Easily reversed (decide quickly):**
- Variable/function names
- Internal implementation details
- Code organization within a file
- Comments and documentation

**Moderately reversible (some thought):**
- File/module organization
- Internal APIs between your own components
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

Questions to ask:
- Is the problem real or hypothetical?
- How often does this actually happen?
- What's the cost of the current state vs. the cost of building this?
- Could we solve 80% of the problem with 20% of the effort?
- Is there a manual workaround that's acceptable for now?

*Rationale:* The best code is code you didn't write. This question counteracts the bias toward action.

---

### Decision

**Why this matters:** A review without a clear output is just thinking out loud. Force a commitment.

**Choose one:**

| Decision | When to use | Action |
|----------|-------------|--------|
| **Proceed** | No significant concerns | Start implementation |
| **Proceed with caveats** | Minor concerns that don't change the approach | Note them: ___ then proceed |
| **Revise** | Concerns that would change the approach | Rework the plan before implementing |
| **Ask** | Uncertainty that blocks progress | Clarify with user: ___ |

**Distinguishing caveats from revision:**
- **Caveat**: Something to keep in mind or document, but doesn't alter the plan
  - Example: "Should add error handling for edge case X"
  - Example: "Will need to update docs after"
- **Revision**: Changes *what* you're building or *how* you're building it
  - Example: "Need different data structure for performance"
  - Example: "Should use existing service instead of building new"

---

## Quick Reference

For when you've internalized the rationale and just need the prompts:

### Triage
- **Minimal** (<50 lines, single file, no new deps): Simplicity only
- **Partial** (clear requirements, familiar, reversible): Understanding + Simplicity
- **Full** (ambiguous, new patterns, critical): All sections

### Understanding
- What would change my approach if I learned it?
- What am I taking for granted about the input/environment/user?
- What follow-up questions would the user ask?

### Simplicity
- What's the minimum that works? (Existing tool? Config? Less code?)
- Am I addressing unstated requirements? (Flag each, justify or remove)
- Am I adding abstraction before it's needed?

### Risk
- What's the blast radius if this is wrong?
- What's painful to change later?
- Is "do nothing" or "do less" acceptable?

### Decision
- **Proceed** - No concerns
- **Proceed with caveats** - Minor concerns, noting: ___
- **Revise** - Concerns that change the approach
- **Ask** - Need clarification: ___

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
- Minimum: Could we improve the worst parts only instead of full refactor?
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

**Negative scope (do NOT activate):**
- General code review requests (use eng-process:code-review-typescript or eng-process:code-review-python skill)
- Architecture discussions without a specific plan
- Brainstorming sessions
- Requirements gathering
