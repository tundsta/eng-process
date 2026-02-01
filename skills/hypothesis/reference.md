# Hypothesis-Driven Development Reference

This file contains testing methods, timelines, common pitfalls, best practices, and git standards for hypothesis-driven development.

---

## Testing Methods by Assumption Type

### Desirability Tests

**Surveys** - Gather feedback from potential users (async, scalable)

**Interviews** - Deep conversations with target users (rich insights)

**Landing page** - Track signup/interest with non-functional page

**Prototype** - Low-fi mockup to gauge reaction

**Concierge** - Manually deliver value before building

**Wizard of Oz** - Fake automation, manual backend

### Feasibility Tests

**Technical spike** - Time-boxed exploration of unknowns

**Proof of concept** - Build smallest version that proves it works

**Integration test** - Verify external systems work as expected

**Performance test** - Ensure scale/speed requirements achievable

### Viability Tests

**Pre-sales** - Sell before building (LOIs, deposits)

**Pricing test** - Test willingness to pay at different prices

**CAC test** - Run ads to measure acquisition cost

**Market sizing** - Research addressable market size

---

## Timeline Guidance

### User Behavior Change

- Simple habit formation: 1-2 weeks
- Workflow change: 2-4 weeks
- Complex adoption: 1-3 months

### Business Metrics

- Usage/engagement: 1-3 months
- Retention: 3-6 months
- Revenue: 6-12 months

### Testing Timelines

- Survey: 3-7 days
- Interviews: 1-2 weeks (5-10 users)
- Landing page: 1-2 weeks
- Prototype: 2-4 weeks
- Technical spike: 1-5 days (time-boxed!)
- PoC: 2-6 weeks

---

## Common Pitfalls

### ❌ Too Many Assumptions

- **Problem:** Trying to test everything at once
- **Solution:** Focus on 2-3 critical assumptions maximum
- **Red flag:** More than 5 assumptions = unclear strategy

### ❌ Solution-First Thinking

- **Problem:** "We need a chatbot" instead of "Users need quick answers"
- **Solution:** Start with the problem/outcome, not the feature
- **Red flag:** Hypothesis describes features, not user outcomes

### ❌ Unmeasurable Success

- **Problem:** "Users will love it" (not measurable)
- **Solution:** Define specific metrics with numbers
- **Red flag:** No baseline, target, or measurement method

### ❌ Unfalsifiable Hypothesis

- **Problem:** No way to prove it wrong
- **Solution:** Define clear failure criteria
- **Red flag:** No "if X happens, we stop" statement

### ❌ Ignoring Viability

- **Problem:** Focus only on user value, ignore business
- **Solution:** Always include business assumptions
- **Red flag:** Only desirability/feasibility, no viability

### ❌ Testing Known Assumptions

- **Problem:** Wasting time validating things already known
- **Solution:** Map assumptions to identify unknowns
- **Red flag:** Testing "users have email addresses"

### ❌ Building Before Testing

- **Problem:** Jump to code before validating assumptions
- **Solution:** Test riskiest assumptions with minimal investment
- **Red flag:** "Let's build it and see if they use it"

---

## Best Practices

### ✅ Start with Riskiest Assumption

- Test what could kill the idea first
- Use Riskiest Assumption Test (RAT) approach
- Cheapest, fastest test that gives signal

### ✅ Use Minimum Viable Tests

- Don't build to test if you can survey/interview
- Prefer cheap tests over expensive ones
- Get 80% confidence with 20% effort

### ✅ Set Clear Thresholds

- Define success/fail criteria upfront
- Avoid moving goalposts
- Be honest about invalidation

### ✅ Iterate Hypotheses

- Expect to refine based on learning
- Pivot vs persevere decisions
- Document evolution

### ✅ Involve Target Users

- Test with real users, not proxies
- Observe behavior, not just stated preferences
- "Watch what they do, not what they say"

### ✅ Time-Box Tests

- Set deadlines for each test
- Avoid analysis paralysis
- Ship learning, not perfection

---

## Git & Document Standards

### Commit Message Formats

**Initial Hypothesis:**
```
Add hypothesis document

[XYZ hypothesis one-liner]

🤖 Generated with Claude Code
```

**Updates:**
```
Update hypothesis: [what changed]

[Why it changed - learnings from Event Modeling/PoC/user feedback]

🤖 Generated with Claude Code
```

**Examples:**
```
Update hypothesis: pivot from AI-generated to AI-assisted

PoC testing showed users don't trust fully automated summaries.
Revised to collaborative AI assistance model.

🤖 Generated with Claude Code
```

```
Update hypothesis: narrow target segment to SMB

Event modeling revealed enterprise users have different workflows.
Focusing on small-medium business professionals initially.

🤖 Generated with Claude Code
```

### Document Lifecycle

```
Phase 0: Hypothesis Refinement
    ↓
docs/hypothesis.md CREATED
    ↓
[User reviews, commits to git]
    ↓
Phase 1: Event Modeling (reads hypothesis.md)
    ↓
[May update hypothesis based on domain insights]
    ↓
Phase 2: PoC (validates hypothesis)
    ↓
[Updates hypothesis if pivot/invalidation]
    ↓
Phase 3: Full Development
    ↓
[Hypothesis remains as project foundation]
```

### Version Control Best Practices

**✅ Always commit before phase transitions**
- Event Modeling requires committed hypothesis
- Ensures traceability
- Git history shows decision evolution

**✅ Use revision history table**
- Track what changed and why
- Include phase context
- Git commit shows technical change, table shows business reasoning

**✅ No phase numbers in commits**
- Hypothesis can be updated in any phase
- Commit message focuses on what/why changed
- Revision table provides phase context

**✅ Living document**
- Expect updates throughout lifecycle
- Git history = full evolution
- Each commit is learning captured
