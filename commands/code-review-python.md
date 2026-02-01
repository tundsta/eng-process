---
name: code-review-python
description: Review Python code for quality, functional patterns, complexity, and refactoring opportunities
argument-hint: "[file path or description of code to review]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Review the provided Python code using the eng-process:code-review-python skill framework.

If the user provided a file path or directory, read the relevant files first. If the code is in the current conversation context, use that.

Follow the 8 review dimensions from the skill:

1. **Functional vs Object-Oriented** - Unnecessary classes, stateless conversions
2. **Code Volume & Brevity** - Conciseness, redundant abstractions
3. **Single Responsibility** - Function focus, complexity
4. **Error Handling** - Exception usage, domain errors
5. **Type Safety** - Type hints, specificity
6. **Readability & Expressiveness** - Naming, self-documenting code
7. **Testing Considerations** - Testability, side effect isolation
8. **Alignment with Architecture** - Module boundaries, layer violations

Present findings using the structured output format (Summary, Severity, Detailed Recommendations with before/after code examples). Be direct and specific in findings.
