---
name: prd
description: Generate a Lean PRD (hypothesis-driven) for a new feature
argument-hint: "[feature description]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Generate a Lean PRD using the eng-process:prd skill framework.

If the user provided a feature description or file path, use that as input. If the feature is described in the current conversation context, use that.

Follow the skill workflow:

1. **Clarify** - Ask 2-3 clarifying questions with lettered options
2. **Generate** - Create the structured PRD with all applicable sections
3. **Save** - Write to `tasks/prd-[feature-name].md`
4. **Review** - Get human approval before any implementation

Do NOT start implementing. Just create the PRD.
