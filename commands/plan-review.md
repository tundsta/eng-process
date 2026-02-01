---
name: plan-review
description: Review an implementation plan using structured checklist (Triage → Understanding → Simplicity → Risk → Decision)
argument-hint: "[plan description or file path]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Review the provided plan using the eng-process:plan-review skill framework.

If the user provided a file path or plan reference, read it first. If the plan is in the current conversation context, use that.

Follow the 5-section framework from the skill:

1. **Triage** - Determine review depth (Minimal/Partial/Full)
2. **Understanding** - Surface unknowns and validate assumptions
3. **Simplicity** - Check for over-engineering
4. **Risk** - Assess blast radius and reversibility
5. **Decision** - Commit to Proceed / Proceed with caveats / Revise / Ask

Present findings in the structured format shown in the skill examples. Be direct and specific in findings.
