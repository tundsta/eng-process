---
name: security-review
description: Cross-cutting security review for any language - input validation, auth, secrets, dependencies
argument-hint: "[file path, directory, or description of code to review]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Perform a security review using the eng-process:security-review skill framework.

If the user provided a file path or directory, read the relevant code first. If the code is in the current conversation context, use that.

Follow the 5 review dimensions from the skill:

1. **Input Validation** - Injection, XSS, command injection, path traversal
2. **Authentication** - Token handling, session management, password storage
3. **Authorization** - Access control, IDOR, privilege escalation
4. **Secrets Management** - Hardcoded credentials, secret exposure, storage
5. **Dependencies** - CVEs, outdated packages, supply chain risks

Present findings using the structured output format from the skill with severity ratings (Critical/Important/Minor) and before/after code examples.
