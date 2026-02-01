# Event Modeling Templates

This file contains templates for creating event model documents at different levels of detail.

---

## Quick Start Template

Use this template for rapid event modeling sessions or proof-of-concept work.

```markdown
# Event Model: [Feature/System Name]

## Context
[Brief description of what we're modeling]

## Key Events (in order)
1.
2.
3.

## Main User Flows

### Flow 1: [Scenario Name]
- **User sees**: [Read Model]
- **User does**: [Command]
- **System validates**: [Business rules]
- **Results in**: [Events]
- **User now sees**: [Updated Read Models]

### Flow 2: [Another Scenario]
...

## Automated Policies
- When [Event] happens → [Command] is triggered

## Open Questions
- [ ] Question 1
- [ ] Question 2
```

---

## Comprehensive Template

Use this template for detailed event modeling with full documentation.

```markdown
# Event Model: [System Name]

## Overview
[What are we building and why]

## Boundaries
**In Scope:**
-

**Out of Scope:**
-

## Events Timeline
| # | Event | Description | Triggered By |
|---|-------|-------------|--------------|
| 1 | | | |
| 2 | | | |

## Detailed Flows

### Flow: [User Story/Scenario]

#### Read Model: [Name]
**Purpose**:
**Displays**:
-
**Updated By**:
-

#### Command: [Name]
**Purpose**:
**Input Data**:
-
**Actor**:
**Preconditions**:
-

#### Aggregate: [Domain Object]
**Responsibilities**:
-
**Business Rules**:
-
**Invariants**:
-

#### Events Produced
1. **[EventName]**
   - When:
   - Data:

2. **[EventName]**
   - When:
   - Data:

#### Policies (Automated Reactions)
1. **[PolicyName]**
   - Triggered by:
   - Executes:
   - Results in:

#### Updated Read Models
- [Model1]:
- [Model2]:

## Error Scenarios

### Scenario: [Error Condition]
- **Command**:
- **Validation Fails**:
- **Result**: [Error Event]
- **User Sees**:

## Technical Notes
[Implementation considerations, but keep light]

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| | | |

## Next Steps
- [ ]
- [ ]
```
