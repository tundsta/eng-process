---
name: eng-process:hypothesis
description: Provides XYZ hypothesis format, assumption mapping framework (Desirability/Feasibility/Viability), Product Mode and Personal Mode templates, testing methods, and best practices for hypothesis-driven product development.
---

# Hypothesis-Driven Development

## Overview & Core Concepts

Hypothesis-driven development validates **WHY** you're building something before committing significant resources. It reduces waste by testing critical assumptions early, enabling informed go/no-go decisions.

### Two Modes

**Product Mode** - Full validation for products with external users:
- Complete hypothesis with assumption mapping
- User and business validation
- Measurable success criteria
- Go/no-go framework

**Personal Mode** - Streamlined for personal projects:
- Problem + feasibility check only
- ROI calculation (time investment vs benefit)
- Build/Spike/Don't Build decision
- Optional upgrade path to Product Mode

### When to Use Each Mode

**Use Product Mode when:**
- Building for external users
- Seeking product-market fit
- Need stakeholder alignment
- Planning substantial investment
- Require validation metrics

**Use Personal Mode when:**
- You are the primary user
- Solving your own problem
- Personal productivity tool
- Learning/experimentation
- May productize later

---

## XYZ Hypothesis Format

### Structure

```
If we [X] for [Y], then [Z] will happen because [reason].
```

**Components:**
- **X** = Solution/intervention you're building
- **Y** = Target users/segment
- **Z** = Expected outcome (measurable)
- **reason** = Why you believe this will work (core insight)

### Examples

**Good:**
```
If we provide AI meeting summaries for busy professionals in back-to-back
meetings, then they will save 2+ hours per week because they won't need to
manually review notes or chase action items.
```

**Poor (too vague):**
```
If we build a productivity app for users, then they will be more productive.
```

### Writing Good Hypotheses

✅ **Specific** - Define exact users and outcomes
✅ **Measurable** - Quantify expected results
✅ **Causal** - "because" explains the mechanism
✅ **Testable** - Can be validated or invalidated
✅ **Focused** - One core insight, not multiple ideas

❌ **Avoid:**
- Vague users ("everyone", "people")
- Unmeasurable outcomes ("better", "happier")
- Solution descriptions without outcomes
- Multiple hypotheses in one statement

---

## Assumption Mapping

### The Three Types of Assumptions

**Desirability** - Will users want this?
- Do they have the problem?
- Is it painful enough to act on?
- Will they use our solution?
- Will they prefer it to alternatives?

**Feasibility** - Can we build this?
- Is it technically possible?
- Can we integrate required systems?
- Do we have the skills/resources?
- Can we build it in reasonable time?

**Viability** - Should we build this?
- Will users pay for it?
- Can we acquire customers profitably?
- Is the market large enough?
- Does it align with business goals?

### The 2x2 Assumption Map

```
                    UNKNOWN
                       |
    Test Later     │   │ CRITICAL TESTS
    (Low priority) │ 3 │ (Test first!)
                   │   │ 1  2
─────────────────────────────────────
    Ignore         │   │ Evidence Exists
    (Known + low)  │   │ (Validate quickly)
                   │   │ 4
                    KNOWN
    ↑
    |
IMPORTANCE
```

**Quadrants:**
1. **Top-Right (Unknown + Important)** - Critical tests, highest priority
2. **Bottom-Right (Known + Important)** - Validate evidence is correct
3. **Top-Left (Unknown + Unimportant)** - Test later or defer
4. **Bottom-Left (Known + Unimportant)** - Ignore

### Mapping Process

**Step 1: Extract Assumptions from XYZ Hypothesis**

From each component, identify what must be true:
- **From X (solution):** Feasibility assumptions
- **From Y (users):** Desirability + Viability assumptions
- **From Z (outcome):** Desirability assumptions
- **From reason:** Core assumptions about causality

**Step 2: Categorize Each Assumption**

For each assumption, determine:
- **Type:** Desirability / Feasibility / Viability
- **Importance:** Critical to success? Or nice-to-have?
- **Evidence:** Do we know this? Or is it uncertain?

**Step 3: Plot on Grid**

Place each assumption in the appropriate quadrant based on:
- **Y-axis:** How important is this? (High = must be true for success)
- **X-axis:** How much evidence do we have? (Right = unknown/uncertain)

**Step 4: Prioritize Tests**

Test assumptions in this order:
1. Top-Right first (critical + unknown)
2. Bottom-Right second (validate known assumptions)
3. Top-Left third (if time permits)
4. Bottom-Left last (or never)

### Assumption Map Formats

**ASCII Format (for markdown):**
```
                    UNKNOWN
                       |
              │   │ Users trust AI summaries
              │   │ Can detect action items
              │   │
─────────────────────────────────────
              │   │ Users spend 30+ min on email
              │   │ Manual review is bottleneck
                   │
                    KNOWN
    ↑
IMPORTANCE
```

**Table Format (detailed):**

| # | Assumption | Type | Known/Unknown | Importance | Quadrant |
|---|------------|------|---------------|------------|----------|
| 1 | Users trust AI summaries | Desirability | Unknown | High | Top-Right |
| 2 | Can detect action items | Feasibility | Unknown | High | Top-Right |
| 3 | Market is 500k+ users | Viability | Unknown | Medium | Top-Left |
| 4 | Users spend 30+ min on email | Desirability | Known | High | Bottom-Right |

---

## Using Templates and Reference Material

This skill provides additional resources through progressive disclosure:

[templates.md](./templates.md) - Load when creating hypothesis documents:
- Product Mode Template (complete hypothesis document)
- Personal Mode Template (simplified for personal projects)
- Upgrade Path (Personal → Product transition)

[reference.md](./reference.md) - Load when planning tests or need guidance:
- Testing Methods by Assumption Type
- Timeline Guidance for validation
- Common Pitfalls to avoid
- Best Practices for hypothesis-driven development
- Git & Document Standards

To access these, simply ask: "Show me the Product Mode template" or "What testing methods should I use?"

---

## Summary

**Hypothesis-driven development:**
- Validates WHY before HOW
- Reduces waste through early testing
- Enables informed go/no-go decisions

**Two modes:**
- Product: Full validation (external users)
- Personal: Simplified (personal projects)

**Output artifact:**
- `docs/hypothesis.md` (version controlled)

**Key frameworks:**
- XYZ hypothesis format
- Assumption mapping (2x2 grid)
- Priority testing (critical unknowns first)

**Integration:**
- Feeds into Event Modeling (Phase 1)
- Guides PoC scope (Phase 2)
- Foundation for development (Phase 3)
