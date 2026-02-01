# PRD Template for Ralph-Beads

This template produces PRDs that convert cleanly to beads slices.

---

# [Feature Name]

## Overview

**One-sentence summary:** [What users can do after this feature ships]

**Why now:** [Business context or user pain being solved]

## User Outcomes

List what users can **do** after each capability ships (not what we build):

1. **[User role]** can [action] and sees [result]
2. **[User role]** can [action] and sees [result]
3. ...

## User Journeys

### Journey 1: [Primary Flow Name]

```
Trigger: [What starts this flow]
1. User [action]
2. System [response]
3. User [action]
4. System [response]
5. End state: [What user sees/has accomplished]
```

### Journey 2: [Secondary Flow Name]

```
Trigger: [What starts this flow]
1. User [action]
2. System [response]
...
```

## Success Criteria

How we know the feature works (user-visible outcomes):

- [ ] [User sees/can do X]
- [ ] [User sees/can do Y]
- [ ] [Error case shows Z]

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| [Edge case 1] | [What user sees] |
| [Edge case 2] | [What user sees] |
| [Empty state] | [What user sees] |
| [Error state] | [What user sees] |

## Out of Scope

Explicitly NOT included (prevents scope creep):

- ❌ [Feature that looks related but isn't this version]
- ❌ [Optimization that can wait]
- ❌ [Nice-to-have we're deferring]

## Technical Context

**For the implementer (Claude), not spec:**

- Existing patterns to follow: [relevant code areas]
- Dependencies: [APIs, libraries already in use]
- Constraints: [performance, compatibility requirements]

---

# Example: Filled Template

---

# User Profile Management

## Overview

**One-sentence summary:** Users can view and edit their profile information including display name and avatar.

**Why now:** Users currently have no way to personalize their account, leading to confusion in multi-user contexts.

## User Outcomes

1. **User** can view their profile page and sees their current information
2. **User** can change their display name and sees it updated across the app
3. **User** can upload an avatar and sees it in the header
4. **User** can see when they joined and their email

## User Journeys

### Journey 1: View Profile

```
Trigger: User clicks avatar in header → "Profile"
1. User sees profile page with current info
2. User sees: display name, email, avatar, join date
End state: User knows their account information
```

### Journey 2: Edit Display Name

```
Trigger: User clicks "Edit" on profile page
1. User sees editable form with current display name
2. User changes name and clicks "Save"
3. System shows "Profile updated" message
4. User sees new name in header and profile
End state: Display name updated everywhere
```

### Journey 3: Upload Avatar

```
Trigger: User clicks avatar on profile page
1. User sees file picker
2. User selects image file
3. System shows upload progress
4. User sees new avatar in profile and header
End state: Avatar updated everywhere
```

## Success Criteria

- [ ] User sees profile page with all their information
- [ ] User can change display name and it persists
- [ ] User can upload avatar and it appears in header
- [ ] Invalid image types show clear error message

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| No avatar set | Show default initials avatar |
| File too large (>5MB) | Show "Image must be under 5MB" |
| Invalid file type | Show "Only JPG, PNG, GIF allowed" |
| Empty display name | Show "Display name required" |
| Very long display name | Truncate at 50 chars with error |

## Out of Scope

- ❌ Password change (separate security feature)
- ❌ Email change (requires verification flow)
- ❌ Delete account (separate destructive action)
- ❌ Privacy settings (future feature)

## Technical Context

- Follow existing form patterns in `src/components/forms/`
- Use existing `uploadFile()` utility for avatar
- Display name stored in `users.display_name` column
- Avatar URL stored in `users.avatar_url` column

---

# Conversion Notes

When converting this PRD to beads:

**Walking skeleton:** Journey 1 (View Profile)
- Proves the profile page route and data fetch work

**Subsequent slices:**
1. View profile (skeleton) - no deps
2. Edit display name - deps on #1
3. Upload avatar - deps on #1

**Each slice will have:**
- Description: What layers it touches
- Acceptance: The success criteria relevant to that slice
- Design: Technical context as implementation hints
