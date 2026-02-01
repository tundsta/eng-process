---
name: performance-review
description: Cross-cutting performance review for algorithmic complexity, database queries, memory, concurrency, and caching
argument-hint: "[file path, directory, or description of code to review]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Perform a performance review using the eng-process:performance-review skill framework.

If the user provided a file path or directory, read the relevant code first. If the code is in the current conversation context, use that.

Follow the 5 review dimensions from the skill:

1. **Algorithmic Complexity** - O(n²) patterns, data structures, memoization
2. **Database Performance** - N+1 queries, indexes, unbounded queries
3. **Memory Management** - Leaks, unbounded caches, resource cleanup
4. **Concurrency** - Race conditions, deadlocks, thread safety
5. **Caching Opportunities** - Repeated computations, I/O caching, CDN

Present findings using the structured output format from the skill (Summary, Severity, Detailed Recommendations with before/after code).
