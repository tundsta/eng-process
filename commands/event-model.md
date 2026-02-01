---
name: event-model
description: Guide through Event Modeling process for designing event-driven systems (events, commands, read models, policies)
argument-hint: "[system or feature to model]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

Guide the user through Event Modeling using the eng-process:event-model skill framework.

If the user provided a system or feature description, use that as the starting point. Otherwise, ask what system or feature they want to model.

Follow the 6-step process from the skill:

1. **Identify Key Events** - Brainstorm business events in the domain
2. **Identify Commands** - What actions trigger each event
3. **Identify Read Models** - What users need to see to make decisions
4. **Map Complete Flow** - Connect read models, commands, aggregates, and events
5. **Identify Policies** - Automated reactions (event → command chains)
6. **Refine and Validate** - Walk through scenarios, fill gaps

Use the templates and examples from the skill's supporting files when needed. Present the final model in one of the output formats (text-based, mermaid diagram, or structured table).
