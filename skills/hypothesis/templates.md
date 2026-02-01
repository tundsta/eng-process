# Hypothesis Document Templates

This file contains complete templates for creating hypothesis documents in both Product and Personal modes.

---

## Product Mode Template

### Complete Hypothesis Document

```markdown
# Hypothesis: [Project Name]

> **Status:** Draft | Validated | Invalidated | Pivoted
> **Date:** YYYY-MM-DD
> **Mode:** Product

---

## Core Hypothesis (XYZ Format)

If we [build X] for [Y users], then [Z outcome] will happen because [reason].

---

## Assumption Map

                    UNKNOWN
                       |
              │   │ 1. [Critical assumption]
              │ 3 │ 2. [Critical assumption]
              │   │
─────────────────────────────────────
              │   │ 4. [Known assumption]
              │   │ 5. [Known assumption]
                   │
                    KNOWN
    ↑
IMPORTANCE

### Critical Assumptions (Top-Right: Test First)

| # | Assumption | Type | Test Method | Success Criteria | Fail Criteria | Timeline | Cost |
|---|------------|------|-------------|------------------|---------------|----------|------|
| 1 | [assumption] | Desirability | [method] | [criteria] | [criteria] | [time] | [cost] |
| 2 | [assumption] | Feasibility | [method] | [criteria] | [criteria] | [time] | [cost] |

### Supporting Evidence (Bottom-Right: Validate)

| # | Assumption | Evidence Source | Confidence | Validation Needed |
|---|------------|-----------------|------------|-------------------|
| 4 | [assumption] | [source] | High/Medium/Low | [quick check] |
| 5 | [assumption] | [source] | High/Medium/Low | [quick check] |

### Lower Priority (Top-Left: Test Later)

| # | Assumption | Type | Defer Until |
|---|------------|------|-------------|
| 3 | [assumption] | Viability | After PoC success |

---

## Validation Plan

**Phase 2 (PoC) Scope:**
- **Primary validation:** [Critical assumption #1]
- **Secondary validation:** [Critical assumption #2]
- **Critical path:** [Workflow that must work to test hypotheses]

**Go/No-Go Decision Criteria:**

✅ **GO** → Proceed to Phase 1 (Event Modeling) if:
- [Specific success criteria for critical assumptions]
- [Minimum threshold for proceeding]

🔄 **PIVOT** → Revise hypothesis if:
- [Partial validation scenarios]
- [What would cause re-thinking approach]

❌ **STOP** → Abandon if:
- [Clear invalidation criteria]
- [When to cut losses]

---

## Phase 1 Handoff: Event Modeling Focus

**Workflows to model:**
1. [Workflow 1] - validates assumption #1
2. [Workflow 2] - validates assumption #2

**Critical path workflow:**
[The primary workflow for PoC - must work end-to-end]

**Success metrics to capture:**
- [Metric 1]: [How to measure, data needed]
- [Metric 2]: [How to measure, data needed]

**Data contracts needed:**
- [What data must be captured for validation]

---

## Revision History

| Date | Change | Reason | Phase |
|------|--------|--------|-------|
| YYYY-MM-DD | Initial hypothesis | Project kickoff | 0 |

---

## Notes

[Any additional context, constraints, or considerations]
```

---

## Personal Mode Template

### Simplified Hypothesis Document

```markdown
# Personal Project: [Project Name]

> **Status:** Building | Testing | Shipped | Abandoned
> **Date:** YYYY-MM-DD
> **Mode:** Personal (may upgrade to Product later)

---

## My Problem

[Clear description of what's annoying you]

**Current workaround:** [What you do now]
**Cost:** [Time/frustration quantified - e.g., "15 min per day, 3x per week = 45 min/week"]

**Worth solving?**
- [ ] Happens frequently (multiple times per week)
- [ ] Current workaround is annoying
- [ ] Would save me >1 hour/week OR significantly reduce frustration

---

## Solution Hypothesis

If I build [X], then I'll [achieve Y] because [reason].

---

## Feasibility Check

**Technical unknowns:**
- [ ] [Assumption 1] → **Status:** Known | Unknown | Spike Needed
- [ ] [Assumption 2] → **Status:** Known | Unknown | Spike Needed
- [ ] [Assumption 3] → **Status:** Known | Unknown | Spike Needed

**Time investment:**
- Estimated build time: [X hours/days]
- Expected usage: [Y times per week]
- Time saved per use: [Z minutes]
- **Break-even point:** [# of uses] uses = ~[weeks] weeks

**Decision:**
- [x] BUILD IT | SPIKE FIRST | DON'T BUILD

**Rationale:** [Why this decision - ROI positive? Technical feasibility clear?]

---

## Next Steps

1. [ ] [Immediate action - spike, build, or abandon]
2. [ ] [Second action]
3. [ ] [Third action]

---

## 🔄 Upgrade to Product Mode?

**Consider upgrading if:**
- [ ] Works well and others express interest
- [ ] Seeing potential for monetization
- [ ] Want to validate market demand
- [ ] Planning to share publicly

**Evidence to collect while using:**
- **Actual time saved:** [Track this metric]
- **Friction points:** [Note what's annoying]
- **Feature requests:** [What do you wish it did?]
- **Potential users:** [Who else has this problem?]

**To upgrade:** Re-run hypothesis refinement in Product Mode

---

## Revision History

| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Initial | Personal project kickoff |

---

## Notes

[Any technical notes, resources, or considerations]
```

---

## Upgrade Path: Personal → Product

When personal project shows promise:

1. **Keep Personal Mode section** (shows origin story)
2. **Add Product Mode sections** below
3. **Result:** Document shows evolution from personal to product

**Trigger for upgrade:**
- Others ask to use it
- You see market opportunity
- Want to validate productization

**Process:**
- Say: "Let's upgrade [project name] to Product Mode"
- Subagent reads existing personal hypothesis
- Asks Product Mode questions (users, market, business)
- Appends Product sections to document
