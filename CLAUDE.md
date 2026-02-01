# Eng-Process Plugin Development

## Overview

Engineering process plugin providing structured workflows across three domains: planning, code review, and development patterns. Contains 12 skills and 12 commands with flat naming.

## Versioning

**Single source of truth**: `.claude-plugin/plugin.json` is the only place the version lives.

- **MINOR** (0.1.0 -> 0.2.0): New commands or skills
- **PATCH** (0.1.0 -> 0.1.1): Bug fixes, skill/command content improvements

## Directory Structure

```
.claude-plugin/
  plugin.json          # Plugin manifest (version lives here only)

commands/              # All commands at root level (12)
  hypothesis.md
  event-model.md
  prd.md
  prd-beads-slices.md
  plan-review.md
  review-all.md
  security-review.md
  performance-review.md
  data-review.md
  code-review-typescript.md
  code-review-python.md
  functional-core.md

skills/                # All skills at root level (12)
  hypothesis/
  event-model/
  prd/
  prd-beads-slices/
  plan-review/
  review-all/
  security-review/
  performance-review/
  data-review/
  code-review-typescript/
  code-review-python/
  functional-core/
```

## Command-to-Skill Mapping

Each command invokes a corresponding skill. Commands are thin entry points; skills contain the actual logic and instructions. Commands and skills use the same flat names.

| Command | Skill |
|---------|-------|
| `hypothesis` | `hypothesis` |
| `event-model` | `event-model` |
| `prd` | `prd` |
| `prd-beads-slices` | `prd-beads-slices` |
| `plan-review` | `plan-review` |
| `review-all` | `review-all` |
| `security-review` | `security-review` |
| `performance-review` | `performance-review` |
| `data-review` | `data-review` |
| `code-review-typescript` | `code-review-typescript` |
| `code-review-python` | `code-review-python` |
| `functional-core` | `functional-core` |

## Skill Compliance Checklist

When adding or modifying skills:

### YAML Frontmatter (Required)

- [ ] `name:` present, lowercase-with-hyphens
- [ ] `description:` uses **third person**: "This skill should be used when..." (NOT "Use this skill when...")
- [ ] `description:` includes trigger phrases users might say (e.g., "security review", "check vulnerabilities")

### Description Convention

Write descriptions that tell Claude **when** to invoke the skill:

```yaml
description: >
  This skill should be used when reviewing code for security vulnerabilities,
  checking authentication patterns, or auditing secrets management. Triggers
  on "security review", "check security", "vulnerability check".
```

Key points:
- Third-person declarative style
- List specific trigger phrases at the end
- Describe the situation, not instructions

### Reference Links

- [ ] All files in `references/` linked as `[filename.md](./references/filename.md)`
- [ ] All files in `assets/` linked as `[filename](./assets/filename)`
- [ ] No bare backtick references - use proper markdown links

### Writing Style

- [ ] Imperative/infinitive form (verb-first instructions)
- [ ] Avoid second person ("you should") - use objective language

## Pre-Commit Checklist

- [ ] Version bumped in `.claude-plugin/plugin.json`
- [ ] Skill frontmatter compliant (third-person description, trigger phrases)
- [ ] Reference files properly linked (no bare backtick paths)
- [ ] Command correctly invokes its corresponding skill
