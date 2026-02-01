---
name: review-all
description: Run comprehensive parallel code review across security, performance, data integrity, and language-specific quality
argument-hint: "[file paths, PR reference, or scope description]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Run a comprehensive code review using the eng-process:review-all skill framework.

If the user provided file paths or a PR reference, use those to determine scope. Otherwise, detect scope from git changes.

Follow the orchestration logic from the skill:

1. **Analyze Scope** - Determine files to review and detect languages/data layer changes
2. **Select Reviewers** - Choose which review skills to spawn based on detected scope
3. **Spawn Parallel Tasks** - Run all selected reviewers in parallel using Task tool
4. **Aggregate Results** - Merge findings into unified report organized by severity

Present the final unified report in the structured format shown in the skill.
