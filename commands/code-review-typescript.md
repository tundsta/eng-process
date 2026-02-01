---
name: code-review-typescript
description: Review TypeScript code for quality, functional patterns, complexity, and refactoring opportunities
argument-hint: "[file path or description of code to review]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Review the provided TypeScript code using the eng-process:code-review-typescript skill framework.

If the user provided a file path or code reference, read it first. If the code is in the current conversation context, use that.

Follow the review dimensions and checklist from the skill:

1. **Functional vs Object-Oriented** - Check for unnecessary classes
2. **Code Volume & Brevity** - Look for redundant abstractions
3. **Single Responsibility** - Verify each function does one thing
4. **Error Handling** - Check for explicit error handling with discriminated unions
5. **Type Safety** - Verify proper use of interfaces vs types
6. **Readability & Expressiveness** - Check naming and self-documentation
7. **Testing Considerations** - Assess testability and side effect isolation
8. **Alignment with Architecture** - Verify module boundaries respected

Present findings using the structured output format (Summary, Severity, Detailed Recommendations with before/after code examples).
