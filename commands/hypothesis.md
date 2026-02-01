---
name: hypothesis
description: Develop and refine product hypotheses using XYZ format, assumption mapping, and validation planning (Product or Personal mode)
argument-hint: "[project name or description]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Help the user develop their hypothesis using the eng-process:hypothesis skill framework.

If the user provided a project name or description, use that as context. If not, ask what they're building.

Guide them through the hypothesis development process:

1. **Mode Selection** - Determine Product Mode or Personal Mode
2. **Problem Discovery** - Understand the problem they're solving
3. **XYZ Hypothesis** - Craft hypothesis in "If we [X] for [Y], then [Z] because [reason]" format
4. **Assumption Mapping** - Map assumptions on Desirability/Feasibility/Viability and Known/Unknown axes
5. **Validation Planning** - Prioritize tests for critical unknowns

Load templates.md when creating the hypothesis document. Load reference.md when the user needs testing methods, timeline guidance, or best practices.

Output artifact: `docs/hypothesis.md` in the project directory.
