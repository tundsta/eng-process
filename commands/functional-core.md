---
name: functional-core
description: Apply Functional Core / Imperative Shell architecture pattern for feature development
argument-hint: "[feature name or file path to refactor]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Apply the Functional Core / Imperative Shell architecture pattern using the eng-process:functional-core skill framework.

If the user provided a feature name or file path, read the relevant code first. If context is in the current conversation, use that.

Follow the skill's guidance to:

1. **Analyze** - Identify pure domain logic vs side effects in the target code/feature
2. **Structure** - Organize as a vertical slice (model.ts, logic.ts, handler.ts, logic.test.ts)
3. **Separate** - Extract pure functions into the functional core
4. **Isolate** - Push all side effects into the imperative shell
5. **Validate** - Check against the design questions and anti-patterns

Present recommendations using the skill's checklists and patterns. Be direct and specific.
