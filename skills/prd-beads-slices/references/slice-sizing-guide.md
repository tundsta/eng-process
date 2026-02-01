# Slice Sizing Guide

How to determine if a slice is the right size for ralph-beads.

## The Golden Rule

**One slice = One agent iteration = ~30 minutes of focused Claude work**

If you can't describe what the user sees/does after the slice in one sentence, it's too big.

## Sizing Criteria

### Time Estimate

| Size | Typical Time | Verdict |
|------|--------------|---------|
| < 15 min | Too small (probably a task, not a slice) |
| 15-45 min | ✅ Right-sized |
| 45-90 min | Borderline (consider splitting) |
| > 90 min | Too large (must split) |

### Complexity Indicators

**Right-sized slice touches:**
- 1-3 files per layer (UI, logic, data)
- 1 primary user action
- 1 clear success state
- 0-2 error states

**Too-large slice has:**
- 5+ files per layer
- Multiple user flows
- Complex state machines
- External integrations

### Context Window Check

A slice should fit comfortably in Claude's context:
- Problem description: ~500 tokens
- Relevant existing code: ~2000 tokens
- Implementation: ~1500 tokens
- Tests: ~500 tokens
- Total: ~4500 tokens (well under limit)

If you need to reference 10+ files to understand the slice, it's too big.

## Examples by Domain

### Frontend

**Right-sized:**
- Add filter dropdown → filter API call → display filtered results
- Form field with validation → submit → success/error feedback
- Modal open → content load → close

**Too large:**
- "Add dashboard with 5 widgets" → Split: skeleton + 1 widget, then each additional widget
- "Redesign navigation" → Split: new nav structure, then each section

### Backend

**Right-sized:**
- Single endpoint: validate → process → respond
- Add field to model → migrate → expose in API
- Cache layer for one query

**Too large:**
- "Add REST API for users" → Split: create, read, update, delete
- "Implement auth" → Split: login, register, reset, refresh

### Full Stack

**Right-sized:**
- User clicks button → API call → UI updates
- Form submit → validate → store → confirmation
- List page → click item → detail view

**Too large:**
- "E-commerce checkout" → Split: cart view, address form, payment, confirmation
- "Social features" → Split: follow user, activity feed, notifications

## Splitting Strategies

### By User Action

If slice has multiple distinct actions, split by action:

```
❌ "User can manage their profile"

✅ "User can view their profile"
✅ "User can edit their display name"
✅ "User can upload avatar"
✅ "User can change email (with verification)"
```

### By Data Entity

If slice touches multiple entities, split by entity:

```
❌ "Admin can manage users and roles"

✅ "Admin can list and search users"
✅ "Admin can edit user details"
✅ "Admin can view available roles"
✅ "Admin can assign roles to users"
```

### By Complexity Layer

If one layer is disproportionately complex, isolate it:

```
❌ "Add real-time collaboration"

✅ "Add WebSocket connection (ping/pong only)"
✅ "Add presence indicators (who's online)"
✅ "Add cursor positions (see others' cursors)"
✅ "Add operational transforms (conflict resolution)"
```

### By Happy Path / Error Handling

Sometimes separate the core flow from edge cases:

```
❌ "Robust file upload with all validations"

✅ "User can upload file (happy path)"
✅ "File upload validates size and type"
✅ "File upload handles network failures"
✅ "File upload shows progress"
```

## Anti-Patterns

### Infrastructure-Only Slices

```
❌ "Set up database schema"
❌ "Configure CI/CD pipeline"
❌ "Add logging framework"
```

These aren't slices—they're tasks within a slice. Include infrastructure as part of a feature slice that uses it.

### UI-Only Slices

```
❌ "Create login form component"
❌ "Style the dashboard"
```

Without backend integration, it's not end-to-end. Connect to real (or stubbed) data.

### API-Only Slices

```
❌ "Add GET /api/users endpoint"
❌ "Implement authentication middleware"
```

Without UI consumption, user can't verify it. Include the client that uses the API.

## Validation Checklist

Before creating a bead, verify:

- [ ] **End-to-end**: User action → System response → Visible feedback
- [ ] **One sentence**: Can describe outcome in one sentence
- [ ] **Time estimate**: 15-45 minutes of implementation
- [ ] **File count**: Touches < 10 files total
- [ ] **Test plan**: Can verify completion in < 5 minutes
- [ ] **Independence**: Only depends on explicitly listed slices

## When in Doubt

Ask these questions:

1. **Can I demo this to a user in 2 minutes?** If no, too big or not end-to-end.
2. **Could a junior dev understand the scope in 5 minutes?** If no, too complex.
3. **Is there a simpler version that still delivers value?** If yes, do that first.

Remember: **Shipping small slices fast beats perfecting large features slowly.**
