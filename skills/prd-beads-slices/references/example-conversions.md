# Example PRD Conversions

Full examples of converting PRDs to beads for ralph-beads.

## Example 1: Todo App

### Input PRD

```markdown
# Todo Application

Build a simple todo app where users can:
1. View their todo list
2. Add new todos
3. Mark todos as complete
4. Delete todos
5. Filter by status (all/active/completed)
```

### Analysis

**User outcomes:**
1. User sees their todos
2. User adds new items
3. User tracks completion
4. User removes items
5. User finds specific todos

**Data flow:**
User → UI Action → State Change → Persistence → UI Update

**Walking skeleton:** View list (proves data path works)

**Slice order:**
1. View list (skeleton)
2. Add todo
3. Toggle complete
4. Delete todo
5. Filter todos

### Beads Commands

```bash
# Create epic
bd create -t epic "Todo Application MVP"
# Returns: beads-todo

# Slice 1: Walking skeleton - View list
bd create "User sees their todo list" \
  --type feature \
  --description "Walking skeleton: Data fetch → Render list → Empty state. Proves the data path works end-to-end." \
  --acceptance "- User sees list of todos on page load
- Each todo shows title and status
- Empty list shows 'No todos yet' message
- Loading state shows spinner while fetching" \
  --design "Use local state initially, persist to localStorage. List component with item mapping." \
  --parent beads-todo

# Slice 2: Add todo
bd create "User can add new todo to list" \
  --type feature \
  --description "Extends skeleton: Input form → Create todo → List updates." \
  --acceptance "- User sees input field at top of list
- User types title and presses Enter
- New todo appears at top of list
- Input clears after adding
- Empty title does not add (no-op or error)" \
  --design "Controlled input, optimistic update. Generate UUID for todo ID." \
  --parent beads-todo \
  --deps beads-slice1

# Slice 3: Toggle complete
bd create "User can mark todo as complete/incomplete" \
  --type feature \
  --description "State toggle: Click → Update status → Visual change." \
  --acceptance "- Each todo has clickable checkbox
- Clicking toggles between complete/incomplete
- Completed todos show strikethrough text
- State persists on page refresh" \
  --design "Toggle on checkbox click or todo click. Update state and persist." \
  --parent beads-todo \
  --deps beads-slice1

# Slice 4: Delete todo
bd create "User can delete todo from list" \
  --type feature \
  --description "Removal flow: Delete action → Confirm → Remove from list." \
  --acceptance "- Each todo has delete button (X or trash icon)
- Clicking delete removes todo from list
- Deleted todo does not reappear on refresh
- Delete works for both complete and incomplete todos" \
  --design "No confirmation for MVP (optional enhancement). Immediate removal." \
  --parent beads-todo \
  --deps beads-slice1

# Slice 5: Filter todos
bd create "User can filter todos by status" \
  --type feature \
  --description "Filter UI: Filter controls → Filter logic → Filtered display." \
  --acceptance "- User sees filter options: All, Active, Completed
- Selecting 'Active' shows only incomplete todos
- Selecting 'Completed' shows only complete todos
- Selecting 'All' shows all todos
- Filter state indicated visually (active button)" \
  --design "URL params for filter state (shareable). Simple predicate filter." \
  --parent beads-todo \
  --deps beads-slice3
```

---

## Example 2: Blog CMS

### Input PRD

```markdown
# Blog Content Management System

Authors can:
1. Write and publish blog posts with markdown
2. Save drafts before publishing
3. Edit and update published posts
4. Delete posts
5. Preview markdown rendering

Readers can:
1. Browse all published posts
2. Read individual posts with formatted content
3. Share posts via URL
```

### Analysis

**User outcomes:**
- Author: Create, edit, save, publish, preview, delete posts
- Reader: Browse, read, share posts

**Data flow:**
Author → Editor → Save/Publish → Database → Reader View

**Walking skeleton:** Create and view a post (proves write→read path)

**Slice order:**
1. Create and view post (skeleton)
2. Browse published posts
3. Draft saving
4. Edit posts
5. Delete posts
6. Markdown preview

### Beads Commands

```bash
# Create epic
bd create -t epic "Blog CMS MVP"
# Returns: beads-blog

# Slice 1: Walking skeleton - Create and view
bd create "Author creates post, reader views it" \
  --type feature \
  --description "Walking skeleton: Editor form → Save → Public URL → Rendered view. Proves complete author-to-reader path." \
  --acceptance "- Author sees 'New Post' form with title and body fields
- Author enters content and clicks 'Publish'
- System redirects to public post URL
- Reader sees formatted post with title, content, date
- Post URL is shareable and accessible without login" \
  --design "Simple form, markdown-to-HTML on display. Slug from title for URL." \
  --parent beads-blog

# Slice 2: Browse posts
bd create "Reader browses all published posts" \
  --type feature \
  --description "List view: Fetch published → Render list → Navigate to post." \
  --acceptance "- Reader sees list of all published posts at /blog
- Each post shows title, date, excerpt
- Clicking post navigates to full post
- Posts ordered by date (newest first)
- Empty state if no posts" \
  --design "Index page with post cards. Truncate body for excerpt." \
  --parent beads-blog \
  --deps beads-slice1

# Slice 3: Draft saving
bd create "Author can save post as draft before publishing" \
  --type feature \
  --description "Draft workflow: Save without publish → Resume editing → Publish when ready." \
  --acceptance "- Editor shows 'Save Draft' button alongside 'Publish'
- Clicking 'Save Draft' saves without publishing
- Author sees list of their drafts
- Clicking draft opens editor with saved content
- Draft not visible to readers" \
  --design "Add 'status' field: draft/published. Author-only drafts list." \
  --parent beads-blog \
  --deps beads-slice1

# Slice 4: Edit posts
bd create "Author can edit published and draft posts" \
  --type feature \
  --description "Edit flow: Select post → Load editor → Save changes." \
  --acceptance "- Author sees 'Edit' button on their posts
- Editor loads with existing title and body
- Author modifies content and saves
- Published post URL shows updated content
- Edit timestamp updated" \
  --design "Same editor component, prefilled. Update vs create logic." \
  --parent beads-blog \
  --deps beads-slice3

# Slice 5: Delete posts
bd create "Author can delete their posts" \
  --type feature \
  --description "Deletion: Delete action → Confirm → Remove." \
  --acceptance "- Author sees 'Delete' option on their posts
- Clicking shows confirmation dialog
- Confirming removes post permanently
- Deleted post URL returns 404
- Works for both drafts and published" \
  --design "Soft delete optional (hard delete for MVP). Confirmation modal." \
  --parent beads-blog \
  --deps beads-slice1

# Slice 6: Markdown preview
bd create "Author sees live markdown preview while editing" \
  --type feature \
  --description "Preview pane: Markdown input → Real-time render → Side-by-side view." \
  --acceptance "- Editor shows split view: left markdown, right preview
- Preview updates as author types
- Preview matches final published rendering
- Author can toggle preview on/off
- Code blocks and formatting render correctly" \
  --design "Marked or remark for parsing. Debounce for performance." \
  --parent beads-blog \
  --deps beads-slice4
```

---

## Example 3: API Integration

### Input PRD

```markdown
# Weather Dashboard

Display weather data from external API:
1. Show current weather for user's location
2. Search weather for any city
3. Display 5-day forecast
4. Show weather alerts if any
5. Cache recent searches
```

### Analysis

**User outcomes:**
1. See local weather automatically
2. Look up any city
3. Plan week ahead
4. Know about severe weather
5. Quick access to recent cities

**Data flow:**
User Location/Search → API Call → Parse Response → Display

**Walking skeleton:** Current weather for searched city (proves API integration)

### Beads Commands

```bash
# Create epic
bd create -t epic "Weather Dashboard"
# Returns: beads-weather

# Slice 1: Walking skeleton - Search city weather
bd create "User searches city and sees current weather" \
  --type feature \
  --description "Walking skeleton: Search input → API call → Parse response → Display. Proves external API integration works." \
  --acceptance "- User sees search input for city name
- User enters city and submits
- Current weather displays: temp, conditions, icon
- Invalid city shows 'City not found' error
- Loading state while fetching" \
  --design "OpenWeatherMap API (free tier). Simple search form, display card." \
  --parent beads-weather

# Slice 2: Geolocation weather
bd create "User sees weather for current location automatically" \
  --type feature \
  --description "Auto-detect: Request geolocation → Fetch weather → Display on load." \
  --acceptance "- On page load, browser requests location permission
- If granted: weather for current location displays
- If denied: search is shown with prompt 'Enter a city'
- Location weather uses same display as search result" \
  --design "Navigator.geolocation API. Fallback gracefully if blocked." \
  --parent beads-weather \
  --deps beads-slice1

# Slice 3: 5-day forecast
bd create "User sees 5-day weather forecast" \
  --type feature \
  --description "Extended forecast: Fetch forecast → Parse days → Display timeline." \
  --acceptance "- Below current weather, show 5-day forecast
- Each day shows: date, high/low temp, conditions icon
- Forecast updates when city changes
- Loading state while fetching forecast" \
  --design "Separate API call for forecast. Horizontal scroll or grid layout." \
  --parent beads-weather \
  --deps beads-slice1

# Slice 4: Weather alerts
bd create "User sees active weather alerts for location" \
  --type feature \
  --description "Alerts display: Fetch alerts → Highlight if present → Show details." \
  --acceptance "- If active alerts, show warning banner at top
- Banner shows alert severity and title
- Clicking banner expands to show full alert text
- No banner if no active alerts
- Alerts check on each weather fetch" \
  --design "Alerts in OpenWeatherMap response (where available). Alert component." \
  --parent beads-weather \
  --deps beads-slice1

# Slice 5: Recent searches cache
bd create "User can quickly access recently searched cities" \
  --type feature \
  --description "History feature: Store searches → Display list → Quick select." \
  --acceptance "- Recent searches shown below search input (max 5)
- Clicking recent city fetches its weather
- Most recent search at top of list
- List persists across page refreshes
- User can clear recent searches" \
  --design "localStorage for persistence. Simple array, newest first, cap at 5." \
  --parent beads-weather \
  --deps beads-slice1
```

---

## Conversion Checklist

For each PRD conversion, verify:

- [ ] **Epic created first** (parent for all slices)
- [ ] **Walking skeleton identified** (first slice, no deps)
- [ ] **Dependencies explicit** (--deps for blocking relationships)
- [ ] **Acceptance criteria are visible outcomes** (not implementation)
- [ ] **Design notes are suggestions** (not requirements)
- [ ] **Slice sizes reasonable** (15-45 min each)
- [ ] **Complete end-to-end** (each slice has UI feedback)
