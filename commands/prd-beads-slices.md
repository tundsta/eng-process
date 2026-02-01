---
name: prd-beads-slices
description: Convert PRDs to thin vertical slices as beads issues with proper dependencies and acceptance criteria
argument-hint: "[PRD file path or paste PRD content]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Convert the provided PRD to beads issues using the eng-process:prd-beads-slices skill framework.

If the user provided a file path or PRD reference, read it first. If the PRD is in the current conversation context, use that.

Follow the conversion process from the skill:

1. **Analyze the PRD** - Extract user outcomes, data flow, dependencies
2. **Identify Slices** - Walking skeleton first, then incremental extensions
3. **Create Beads Commands** - Generate `bd create` commands with proper acceptance criteria, design notes, and dependencies

Ensure all slices follow the thin vertical slice principles: end-to-end, minimal, with verifiable acceptance criteria (not implementation details).
