# Acceptance Criteria Guide

How to write effective acceptance criteria for ralph-beads slices.

## Purpose

Acceptance criteria (AC) are the **definition of done** for a slice. They tell Claude:
- When to stop working
- How to verify success
- What the user should see

## The VERIFY Principle

Good AC are **V**isible, **E**xplicit, **R**ealistic, **I**ndependent, **F**inal, **Y**es/No testable.

### Visible

User can SEE the outcome without inspecting code or database.

```
❌ "User record is saved to database"
✅ "User sees their profile page with saved data"

❌ "JWT token is generated"  
✅ "User is redirected to dashboard (proving auth worked)"
```

### Explicit

No ambiguity about what "success" means.

```
❌ "Form validation works"
✅ "Email field shows 'Invalid email format' when user enters 'notanemail'"

❌ "Error handling is implemented"
✅ "When API returns 500, user sees 'Something went wrong. Try again.'"
```

### Realistic

Achievable within the slice scope.

```
❌ "System handles 10,000 concurrent users"
✅ "List loads within 2 seconds for 100 items"

❌ "All edge cases are handled"
✅ "Empty state shows 'No items yet' message"
```

### Independent

Each criterion can be verified on its own.

```
❌ "User completes the full checkout flow"
✅ "User sees order summary before payment"
✅ "User sees confirmation page after payment"
```

### Final

The state after this slice is complete (not intermediate steps).

```
❌ "API endpoint is created"
✅ "User can click 'Refresh' and see updated data"

❌ "Component is rendered"
✅ "User sees their avatar in the header"
```

### Yes/No Testable

Criterion either passes or fails—no "kind of" or "mostly".

```
❌ "Performance is acceptable"
✅ "Page loads in under 3 seconds on 3G connection"

❌ "UX is intuitive"
✅ "Submit button is disabled while form is invalid"
```

## Writing Patterns

### Happy Path Pattern

```markdown
- User [action] and sees [expected result]
```

Examples:
- User clicks "Submit" and sees confirmation message
- User enters valid email and sees green checkmark
- User selects filter and sees filtered results

### Error State Pattern

```markdown
- When [error condition], user sees [error feedback]
```

Examples:
- When password is too short, user sees "Password must be 8+ characters"
- When network fails, user sees "Connection lost. Retrying..."
- When item not found, user sees 404 page

### State Change Pattern

```markdown
- After [action], [state change] is visible to user
```

Examples:
- After saving, user's changes persist on page refresh
- After deletion, item no longer appears in list
- After toggle, setting shows new state

### Loading State Pattern

```markdown
- While [operation], user sees [loading indicator]
```

Examples:
- While submitting, button shows spinner
- While loading data, skeleton placeholders appear
- While uploading, progress bar updates

## Anti-Patterns

### Implementation Details

```
❌ WRONG:
- Use POST /api/users endpoint
- Store in PostgreSQL
- Validate with Zod schema
- Use React Query for caching

✅ RIGHT:
- User enters data and clicks submit
- User sees success message
- New user appears in list
```

### Vague Outcomes

```
❌ WRONG:
- Form works correctly
- User experience is good
- Errors are handled

✅ RIGHT:
- Form submits when all fields are valid
- Submission completes in under 2 seconds
- Invalid email shows specific error message
```

### Testing Steps (Not Outcomes)

```
❌ WRONG:
- Open the browser
- Navigate to /login
- Enter test@example.com
- Click submit

✅ RIGHT:
- User with valid credentials sees dashboard after login
```

### Code References

```
❌ WRONG:
- Call validateUser() before saving
- Use the UserService class
- Return 201 status code

✅ RIGHT:
- User creation succeeds with valid data
- Duplicate email shows "Email already registered"
```

## Templates by Feature Type

### CRUD Feature

```markdown
- User sees list of [items] on page load
- User can add new [item] and it appears in list
- User can edit [item] and changes persist
- User can delete [item] and it disappears from list
- Empty state shows "[No items] message" when list is empty
```

### Form Feature

```markdown
- User sees form with [required fields]
- Submit is disabled until all required fields are valid
- User sees [field-specific] validation errors inline
- Successful submit shows [confirmation] message
- User can clear/reset form
```

### Authentication Feature

```markdown
- Valid credentials: user sees [protected content]
- Invalid credentials: user sees "Invalid email or password"
- Logged-out user visiting [protected route] redirects to login
- User can log out and sees login page
```

### Search/Filter Feature

```markdown
- User enters search term and sees matching results
- No matches shows "No results for [term]"
- User can clear search and see all items
- Results update as user types (if live search)
- Filter persists on page refresh (if required)
```

### File Upload Feature

```markdown
- User can select file and sees filename
- Upload shows progress indicator
- Successful upload shows preview/confirmation
- Invalid file type shows "Only [types] allowed"
- File too large shows "Maximum size is [limit]"
```

## Quantity Guidelines

### Minimum: 2-3 Criteria

At least:
1. One happy path
2. One error state or edge case

### Optimal: 3-5 Criteria

Typical slice:
1. Primary happy path
2. Secondary success state (if any)
3. Primary error handling
4. Edge case (empty state, loading, etc.)
5. Persistence/state verification

### Maximum: 6-7 Criteria

If you need more, the slice might be too big. Consider splitting.

## Verification Strategy

For each criterion, Claude should be able to:

1. **Perform the action** (click, type, navigate)
2. **Observe the result** (message appears, redirect happens)
3. **Conclude pass/fail** (criterion met or not)

If verification requires:
- Database queries → Rewrite to surface in UI
- Log inspection → Rewrite to show user feedback
- Code review → Rewrite to behavioral outcome

## Acceptance Criteria Checklist

Before finalizing AC, verify:

- [ ] All criteria are **user-visible** (not internal implementation)
- [ ] All criteria are **specific** (no "works correctly")
- [ ] All criteria are **testable** (yes/no answer)
- [ ] At least one **happy path** criterion
- [ ] At least one **error/edge case** criterion
- [ ] No **implementation details** (APIs, frameworks, libraries)
- [ ] Total count is **3-7** (not too few, not too many)
