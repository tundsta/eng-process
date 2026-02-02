---
name: eng-process:prd-beads-slices
description: Convert PRDs to thin vertical slices as beads issues. Use when user says "convert PRD to beads", "slice this feature", "help with acceptance criteria", or wants to run the ralph-beads agent loop.
---

# Ralph-Beads Skill

PRD → Beads conversion and autonomous agent loop orchestration.

## When to Use This Skill

Activate when user:

✅ **Has a PRD/feature spec to convert:**
- "Convert this PRD to beads"
- "Break this feature into slices"
- "Create beads from this spec"
- "Turn this plan into tasks"

✅ **Asks about vertical slices:**
- "How should I slice this feature?"
- "Is this slice small enough?"
- "Help me define acceptance criteria"

✅ **Wants to run ralph-beads:**
- "Run ralph on this epic"
- "Start the agent loop"
- "Execute ralph-beads"

## Core Concept: Thin Vertical Slices

**A slice is NOT a user story. It's a vertical feature slice.**

Each slice must:
1. **Touch all layers**: UI → Logic → Data → UI Feedback
2. **Be complete end-to-end**: User can see/verify the result
3. **Be minimal**: One agent iteration (~30 min Claude work)
4. **Have clear acceptance criteria**: Verifiable outcomes, not implementation steps

### Walking Skeleton (First Slice)

The first slice MUST be a walking skeleton:
- Proves the path works end-to-end
- Has NO dependencies on other slices
- May be ugly/minimal—that's fine
- Subsequent slices extend it

### Parallel vs Sequential Slices

**Not all slices need to be sequential.** Slices that share the same parent dependency but don't depend on each other can run in parallel:

```
Walking Skeleton (beads-001)
    ├── Toggle complete (beads-002) --deps beads-001  ← parallel
    ├── Delete todo (beads-003) --deps beads-001      ← parallel
    └── Filter todos (beads-004) --deps beads-002     ← sequential (needs toggle)
```

**Identify parallel opportunities:**
- Same data entity, different operations → often parallel
- Independent user actions → parallel
- One feature consumes another's output → sequential

**Benefits of parallel slices:**
- Ralph can pick any ready slice, maximizing throughput
- Multiple agents can work simultaneously
- Faster epic completion

### Slice Naming Convention

Use consistent naming for clarity:

**Pattern:** `"User can [verb] and sees [outcome]"`

✅ Good names:
- "User can log in and sees dashboard"
- "User can filter list and sees matching items"
- "User can upload avatar and sees it in header"

❌ Avoid:
- Technical terms: "Implement JWT auth" → "User can log in..."
- Vague outcomes: "Add filtering" → "User can filter and sees..."
- Implementation focus: "Create API endpoint" → "User can fetch..."

**Why this matters:**
- Keeps focus on user value, not implementation
- Makes acceptance criteria obvious from title
- Helps prioritize by user impact

### Slice Sizing Guide

**Right-sized** (completable in one iteration):
- "User can log in and see dashboard" (form → validate → session → redirect)
- "User can filter list by status" (dropdown → query → filtered results)
- "User can upload avatar" (picker → upload → store → display)

**Too large** (split into sub-slices):
- "Build authentication system" → login, logout, password reset, session refresh
- "Add dashboard" → skeleton with one metric, then each widget as a slice

**Too small** (not a slice—it's a task within a slice):
- "Add button to form" (no end-to-end)
- "Create database table" (no UI feedback)
- "Write API endpoint" (incomplete path)

## PRD → Beads Conversion

### Step 1: Analyze the PRD

Extract:
- **User outcomes**: What can user DO after each feature?
- **Data flow**: What data moves through the system?
- **Dependencies**: Which features block others?

### Step 2: Identify Slices

For each feature, ask:
1. What's the minimal version that proves it works? (→ walking skeleton)
2. What extensions add value incrementally? (→ subsequent slices)

### Step 3: Create Beads

For each slice, generate a `bd create` command:

```bash
bd create "User can [action] and sees [feedback]" \
  --type feature \
  --description "Vertical slice touching [layers]. [Why it matters]." \
  --acceptance "- User sees [visible outcome 1]
- System shows [visible outcome 2]
- [Verifiable state change]" \
  --design "Use [approach]. Consider [trade-off]." \
  --parent <epic-id>
```

**If slice depends on another:**
```bash
bd create "..." \
  --parent <epic-id> \
  --deps <blocking-slice-id>
```

### Acceptance Criteria Rules

**IS acceptance criteria:**
- "User sees confirmation message" ✓
- "List shows filtered results" ✓
- "Avatar appears in header" ✓
- "Error message explains the problem" ✓

**NOT acceptance criteria (these are design):**
- "Use batchUpdate API" ✗
- "Call validateUser() first" ✗
- "Store in PostgreSQL" ✗
- "Use React Query for caching" ✗

### Design Notes

Design notes capture implementation approach:
- **Can change**: Agent may adapt based on codebase
- **Provide direction**: Not prescriptive, suggestive
- **Include trade-offs**: "Use X because Y, but consider Z"

## Conversion Template

When converting a PRD, output:

```markdown
## Epic: [Feature Name]

### Analysis

**User outcomes identified:**
1. [Outcome 1]
2. [Outcome 2]
...

**Data flow:**
[Brief description of how data moves]

**Slice order:**
1. Walking skeleton: [description]
2. [Extension 1]
3. [Extension 2]
...

### Beads Commands

# Create epic first
bd create -t epic "[Epic title]"

# Walking skeleton (no deps)
bd create "[Slice 1 title]" \
  --type feature \
  --description "[What layers, why]" \
  --acceptance "[Verifiable outcomes]" \
  --design "[Approach]" \
  --parent <epic-id>

# Subsequent slices (with deps)
bd create "[Slice 2 title]" \
  --type feature \
  --description "[What layers, why]" \
  --acceptance "[Verifiable outcomes]" \
  --design "[Approach]" \
  --parent <epic-id> \
  --deps <slice-1-id>
```

## Running Ralph-Beads

After creating beads:

```bash
# Run the agent loop
./ralph-beads.sh --epic <epic-id>

# With iteration limit
./ralph-beads.sh --epic <epic-id> --max-iterations 5
```

### What Ralph Does

1. Checks `bd ready --parent <epic>` for unblocked tasks
2. Pipes EPIC_ID + PROMPT.md to Claude Code
3. Claude picks a task, implements it, commits, closes the bead
4. Loop continues until no tasks remain

### Monitoring Progress

```bash
# Epic completion status (shows all epics)
bd epic status

# Check what's ready (can be worked on now)
bd ready --parent <epic-id>

# Check what's blocked (waiting on dependencies)
bd blocked --parent <epic-id>

# View epic progress with dependency tree
bd show <epic-id>
```

### Validating Slices

After creating slices, verify quality and structure:

```bash
# Check slices have required sections (acceptance criteria, etc.)
bd lint <slice-id-1> <slice-id-2> ...

# See which slices can run in parallel (no blockers)
bd ready --parent <epic-id>

# Dependency graph — shows execution layers and parallel opportunities
bd graph <epic-id>

# Compact view (one line per issue, more scannable)
bd graph <epic-id> --compact

# Tree view of children
bd list --parent <epic-id> --tree
```

**Healthy dependency graph:**
- Walking skeleton has no deps (always ready first, layer 0)
- Most slices depend only on skeleton (parallel, same layer)
- Deep chains (A→B→C→D) suggest slices are too coupled
- Use `bd graph` to visualize: nodes in the same layer can run in parallel

## Example Conversion

### Input PRD

```markdown
# User Authentication

Users should be able to:
1. Register with email/password
2. Log in and see their dashboard
3. Reset password via email
4. Stay logged in across sessions
```

### Output

```markdown
## Epic: User Authentication

### Analysis

**User outcomes:**
1. New user can create account
2. Existing user can access their dashboard
3. Locked-out user can recover access
4. Returning user stays logged in

**Data flow:**
User → Auth Form → API → Database → Session → UI Feedback

**Slice order:**
1. Walking skeleton: Basic login (proves auth path works)
2. Registration (creates users)
3. Password reset (recovery flow)
4. Session persistence (remember me)

### Beads Commands

# Create epic
bd create -t epic "User Authentication"
# Returns: beads-abc

# Slice 1: Walking skeleton (no deps)
bd create "User logs in and sees dashboard" \
  --type feature \
  --description "Vertical slice: Login form → API validation → Session → Dashboard redirect. Proves auth path works end-to-end." \
  --acceptance "- User enters email/password and clicks login
- Valid credentials: user redirected to dashboard
- Invalid credentials: user sees error message
- Dashboard shows user's email" \
  --design "Use JWT with httpOnly cookie. Form validation client-side, auth server-side." \
  --parent beads-abc

# Slice 2: Registration (blocked by login)
bd create "New user can register and access dashboard" \
  --type feature \
  --description "Extends auth: Registration form → Create user → Auto-login → Dashboard." \
  --acceptance "- User enters email/password/confirm
- Valid input: account created, user logged in, sees dashboard
- Duplicate email: user sees 'email already registered'
- Weak password: user sees password requirements" \
  --design "Reuse login flow after registration. Hash passwords with bcrypt." \
  --parent beads-abc \
  --deps beads-def

# Slice 3: Password reset
bd create "Locked-out user can reset password via email" \
  --type feature \
  --description "Recovery flow: Forgot password → Email link → Reset form → Login." \
  --acceptance "- User clicks 'forgot password' and enters email
- User receives email with reset link (valid 1 hour)
- User sets new password and can log in
- Expired/invalid link shows error" \
  --design "Use signed JWT in reset link. Email via configured SMTP." \
  --parent beads-abc \
  --deps beads-def

# Slice 4: Session persistence
bd create "Returning user stays logged in across sessions" \
  --type feature \
  --description "UX improvement: Remember me → Persistent session → Auto-restore." \
  --acceptance "- User checks 'remember me' before login
- User closes browser and reopens: still logged in
- User explicitly logs out: session cleared
- Session expires after 30 days of inactivity" \
  --design "Extend JWT expiry when 'remember me' checked. Refresh token pattern optional." \
  --parent beads-abc \
  --deps beads-def
```

## Common Mistakes

### 1. Technical Tasks Instead of Slices

❌ "Create user table in database"
✅ "User can register and see their profile"

### 2. Implementation Details in Acceptance

❌ "Use POST /api/auth/login endpoint"
✅ "User sees dashboard after successful login"

### 3. Slices Too Large

❌ "Build complete authentication system"
✅ Split into: login, register, reset, persist

### 4. No Walking Skeleton

❌ Starting with "nice to have" features
✅ First slice proves the core path works

### 5. Missing Dependencies

❌ Slices that assume other work is done
✅ Explicit `--deps` for blocking relationships

### 6. Overly Sequential Dependencies

❌ Every slice depends on the previous one (A→B→C→D→E)
✅ Slices that don't share data can be parallel (A→B, A→C, A→D)

### 7. Technical Names Instead of User Outcomes

❌ "Implement JWT authentication middleware"
✅ "User can log in and sees dashboard"

## Keywords for Detection

- PRD, product requirements, feature spec, specification
- beads, slices, vertical slice, walking skeleton
- acceptance criteria, AC, definition of done
- ralph-beads, agent loop, autonomous agent
- convert PRD, break down, decompose, slice feature
- task graph, dependency graph, epic

## References

See bundled reference files for:
- [slice-sizing-guide.md](./references/slice-sizing-guide.md) - Detailed sizing examples
- [acceptance-criteria.md](./references/acceptance-criteria.md) - AC writing patterns
- [example-conversions.md](./references/example-conversions.md) - Full PRD conversion examples
- [prd-template.md](./assets/prd-template.md) - Template for agent-friendly PRDs
