---
name: data-review
description: Cross-cutting data integrity review for migrations, schemas, privacy/GDPR, and transaction safety
argument-hint: "[file path, migration, or description of data changes to review]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Review the provided code or data layer changes using the eng-process:data-review skill framework.

If the user provided a file path or migration reference, read it first. If the changes are in the current conversation context, use that.

Follow the 4 review dimensions from the skill:

1. **Migrations** - Reversibility, data loss risk, downtime, deployment safety
2. **Data Integrity** - Constraints, null handling, referential integrity, validation
3. **Privacy & Compliance** - PII exposure, GDPR/CCPA, access control, data minimization
4. **Transactions** - Atomicity, rollback safety, scope, isolation

Present findings in the structured output format shown in the skill (Summary with risk level, severity counts, then detailed recommendations with before/after code).
