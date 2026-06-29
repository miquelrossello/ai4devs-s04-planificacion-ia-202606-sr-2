# FlowSync MVP — User Stories

> **Based on**: PRD FlowSync v1.0 · Q3 2026
> Assumptions are explicitly marked as `(assumed)`. Identified gaps are flagged as ⚠️ **GAP**.

---

## 📋 Summary of User Stories

| ID | Title | Section PRD |
|----|-------|-------------|
| US-01 | User Registration | 3.1 |
| US-02 | User Login | 3.1 |
| US-03 | User Logout | 3.1 |
| US-04 | Post-Registration Onboarding | 3.1 |
| US-05 | Create Task | 3.2 |
| US-06 | View Task List | 3.2 |
| US-07 | Edit Task | 3.2 |
| US-08 | Delete Task | 3.2 |
| US-09 | Change Task Status | 3.2 |
| US-10 | Filter Tasks by Status | 3.3 |
| US-11 | Default Task Ordering | 3.3 |
| US-12 | Empty State | 3.3 |
| US-13 | Export Tasks to CSV | 3.4 |
| US-14 | Connect Google Account | 3.5 |
| US-15 | Task with Due Date → Calendar Event | 3.5 |
| US-16 | Update Task Date → Update Calendar Event | 3.5 |
| US-17 | Complete/Delete Task → Calendar Event | 3.5 |
| US-18 | Disconnect Google Account | 3.5 |
| US-19 | Handle Google API Errors Gracefully | 3.5 |

---

## 3.1 — Authentication & Account Management

---

### US-01 — User Registration

**As a** visitor, **I want to** create an account with my email and password **so that** I can access FlowSync and manage my tasks privately.

```gherkin
GIVEN I am an unauthenticated visitor on the registration page
WHEN I submit a valid email and a password with at least 8 characters
THEN my account is created
  AND I am redirected to the onboarding welcome screen
  AND my session is established via an access token (assumed)

GIVEN I am on the registration page
WHEN I submit an email that is already registered
THEN the system shows an informative error indicating the email is already in use
  AND the system offers a link or button to navigate to the login page

GIVEN I am on the registration page
WHEN I submit a password with fewer than 8 characters
THEN the form shows a user-friendly validation error describing the minimum length requirement
  AND my account is not created
```

**Acceptance Criteria:**

1. Registration requires exactly two fields: email and password. No additional mandatory fields exist.
2. Password must be at least 8 characters; shorter passwords are rejected with a clear, human-readable error message.
3. A duplicate email submission is blocked, and the user is informed and directed to the login page.
4. On successful registration, the user lands directly on the onboarding screen — not on the login page (assumed).
5. No email verification link is sent (explicitly out of scope per PRD §3.1).
6. No "remember password" / password recovery flow is required in the MVP (explicitly out of scope per PRD §3.1).

> ⚠️ **GAP**: The PRD does not define the session token lifetime (expiry duration). The team must decide how long an access token remains valid before the user needs to re-authenticate.

---

### US-02 — User Login

**As a** registered user, **I want to** log in with my email and password **so that** I can access my tasks.

```gherkin
GIVEN I am an unauthenticated visitor on the login page
WHEN I submit a correct email and password combination
THEN I am authenticated
  AND I am redirected to my task list (assumed)
  AND a session is established via an access token

GIVEN I am on the login page
WHEN I submit an email that is not registered OR an incorrect password
THEN the system shows a user-friendly error
  AND I remain on the login page
  AND no session is created

GIVEN I am on the login page
WHEN I submit an email with invalid format
THEN the system shows a validation error before submitting to the server (assumed)
  AND no network request is made (assumed)
```

**Acceptance Criteria:**

1. Login requires email and password; both fields are mandatory.
2. Invalid credentials (wrong email or wrong password) result in an error message that does not reveal which specific field is wrong (assumed — security best practice).
3. On successful login, the user is redirected to their task list.
4. The session persists across page refreshes without re-authentication (token-based session).
5. No password recovery flow is available in the MVP.

> ⚠️ **GAP**: The PRD does not specify any account lockout or brute-force protection policy (e.g., rate limiting after N failed attempts). The team should define this behavior.

---

### US-03 — User Logout

**As an** authenticated user, **I want to** log out **so that** my session is terminated and my account is protected.

```gherkin
GIVEN I am an authenticated user
WHEN I trigger the logout action
THEN my session (access token) is invalidated
  AND I am redirected to the login page (assumed)
  AND accessing any protected route redirects me back to login
```

**Acceptance Criteria:**

1. A logout action is accessible from the authenticated interface (assumed — a clearly visible logout control exists).
2. After logout, the access token is invalidated server-side.
3. After logout, attempting to navigate to a protected page redirects to the login page.
4. No confirmation dialog is required before logging out (assumed).

---

### US-04 — Post-Registration Onboarding

**As a** newly registered user, **I want to** see a welcome screen after registration **so that** I understand what FlowSync does and can create my first task.

```gherkin
GIVEN I have just completed registration successfully
WHEN I land on the onboarding screen
THEN I see a brief one-sentence explanation of what FlowSync does
  AND I see a clear call-to-action to create my first task
  AND I can navigate directly to task creation from this screen
```

**Acceptance Criteria:**

1. The onboarding screen is shown once, immediately after successful registration.
2. The screen contains at minimum one sentence describing FlowSync's value proposition.
3. The screen contains a clear call-to-action (e.g., a button) that leads to creating the first task.
4. The onboarding screen is not shown again on subsequent logins (assumed — it is post-registration only).

> ⚠️ **GAP**: The PRD describes this as "onboarding mínimo" with one sentence but does not define the exact copy, design, or whether it can be skipped. The team must define the UI content and skip behavior.

---

## 3.2 — Task Management (CRUD)

---

### US-05 — Create Task

**As an** authenticated user, **I want to** create a task with a title and optional fields **so that** I can track my pending work.

```gherkin
GIVEN I am an authenticated user on the task creation form
WHEN I submit a title (non-empty) with no other fields
THEN a new task is created with status "pending"
  AND the task appears in my task list
  AND the due date and description are empty

GIVEN I am on the task creation form
WHEN I submit a title, a description, and a due date
THEN a new task is created with all three fields stored
  AND the task appears in my task list with status "pending"

GIVEN I am on the task creation form
WHEN I try to submit without a title (empty title)
THEN the form shows a validation error requiring a title
  AND no task is created
```

**Acceptance Criteria:**

1. Title is the only mandatory field; description and due date are optional.
2. A task is always created with the status `pending`; no other initial status is possible.
3. Submitting without a title shows a clear, user-readable validation error.
4. The newly created task appears immediately in the task list after creation (assumed).
5. A task belongs exclusively to the authenticated user who created it; it is never visible to other users.

> ⚠️ **GAP**: The PRD does not define the due date format or input control (date only vs. date + time). Given the calendar sync requirement (section 3.5), the time component has significant impact (see Risk §7 on timezones). The team must define this before implementation.

---

### US-06 — View Task List

**As an** authenticated user, **I want to** see all my tasks in a list **so that** I have an overview of my work.

```gherkin
GIVEN I am an authenticated user with existing tasks
WHEN I navigate to the task list view
THEN I see all my tasks
  AND each task displays at minimum its title, status, and due date (if set) (assumed)
  AND the list loads in under 1 second for up to 200 tasks

GIVEN I am an authenticated user
WHEN the task list is loading
THEN only my own tasks are shown — no other user's tasks are ever visible
```

**Acceptance Criteria:**

1. The task list shows all tasks belonging to the authenticated user.
2. Each task item shows at minimum the title and status; due date is shown when set (assumed).
3. The list loads in less than 1 second for a user with up to 200 tasks (NFR from §4).
4. Tasks from other users are never shown.
5. When no tasks exist, an empty state is shown (covered in detail in US-12).

---

### US-07 — Edit Task

**As an** authenticated user, **I want to** edit any field of an existing task **so that** I can keep my tasks up to date.

```gherkin
GIVEN I am an authenticated user viewing my task list
WHEN I open a task and modify its title, description, due date, or any combination
THEN the changes are saved
  AND the updated values are immediately reflected in the task list and task detail

GIVEN I am editing a task
WHEN I try to save with an empty title
THEN a validation error is shown
  AND the task is not updated

GIVEN I am editing a task that is synced with Google Calendar (has a due date and Google connected)
WHEN I change the due date
THEN the corresponding Google Calendar event is updated (covered in detail in US-16)
```

**Acceptance Criteria:**

1. All task fields (title, description, due date, status) can be modified after creation.
2. Saving with an empty title is blocked by a clear validation error.
3. Changes are persisted immediately on save (assumed — no auto-save).
4. The updated task is reflected in the list view without requiring a page reload (assumed).
5. A user can only edit their own tasks; editing another user's task is not possible (assumed — enforced server-side).

---

### US-08 — Delete Task

**As an** authenticated user, **I want to** delete a task **so that** I can permanently remove tasks I no longer need.

```gherkin
GIVEN I am an authenticated user viewing a task
WHEN I trigger the delete action and confirm (assumed)
THEN the task is permanently removed from FlowSync
  AND it no longer appears in my task list
  AND if the task was synced to Google Calendar, the corresponding event is also removed (assumed — consistent with §3.5)

GIVEN I am deleting a task with a linked Google Calendar event and the Google API is unavailable
WHEN the delete action is triggered
THEN the task is deleted from FlowSync regardless
  AND the Google Calendar sync failure is handled gracefully (covered in US-19)
```

**Acceptance Criteria:**

1. A deleted task is permanently removed from the system (not simply archived).
2. The task no longer appears in any filter view after deletion.
3. If the task had a linked Google Calendar event, that event is also removed from Google Calendar.
4. Deletion is irreversible (no undo functionality is mentioned in the PRD).
5. A user can only delete their own tasks (assumed — enforced server-side).

> ⚠️ **GAP**: The PRD does not specify whether a confirmation dialog (e.g., "Are you sure?") is required before deletion. Given that deletion is irreversible, the team should define this UX decision.

---

### US-09 — Change Task Status

**As an** authenticated user, **I want to** change the status of a task **so that** I can reflect its current progress.

```gherkin
GIVEN I am an authenticated user viewing a task with status "pending"
WHEN I change its status to "completed"
THEN the task's status updates to "completed"
  AND the change is reflected in the list view
  AND if synced with Google Calendar, the corresponding event is removed or marked (covered in US-17)

GIVEN I am viewing a task with any status
WHEN I change it to "archived"
THEN the task's status updates to "archived"
  AND it no longer appears in filters that show only "pending" or "completed" tasks

GIVEN I am viewing a task with status "completed" or "archived"
WHEN I change it back to "pending"
THEN the task's status updates to "pending"
  AND it reappears in the pending tasks filter
```

**Acceptance Criteria:**

1. The three valid statuses are `pending`, `completed`, and `archived`. No other values are accepted.
2. A new task always starts as `pending`.
3. A user can transition a task to any of the three statuses from any current status (assumed — no explicit transition restrictions in PRD).
4. The status change is reflected immediately in the task list without a page reload (assumed).
5. Status changes on tasks linked to Google Calendar trigger the corresponding sync behavior defined in US-17.

> ⚠️ **GAP**: The PRD does not specify valid state transitions (e.g., can an `archived` task be set back to `pending`?). The team must define the transition matrix.

---

## 3.3 — Organization & Filtering

---

### US-10 — Filter Tasks by Status

**As an** authenticated user, **I want to** filter my task list by status **so that** I can focus on tasks relevant to my current context.

```gherkin
GIVEN I am viewing my task list
WHEN I apply a filter for status "pending"
THEN only tasks with status "pending" are shown
  AND tasks with status "completed" and "archived" are hidden

GIVEN I am viewing my task list
WHEN I apply a filter for status "completed"
THEN only tasks with status "completed" are shown

GIVEN I am viewing my task list
WHEN I apply a filter for status "archived"
THEN only tasks with status "archived" are shown

GIVEN I have applied a status filter
WHEN I clear or remove the filter
THEN all my tasks are shown again (assumed)
```

**Acceptance Criteria:**

1. Filtering options cover all three statuses: `pending`, `completed`, and `archived`.
2. Applying a filter immediately updates the visible task list.
3. Only the authenticated user's own tasks are returned — regardless of filter.
4. When a filtered view yields zero results, the empty state (US-12) is shown.
5. The currently active filter is visually indicated to the user (assumed).

---

### US-11 — Default Task Ordering

**As an** authenticated user, **I want** my task list to be ordered by relevance for today by default **so that** the most important tasks are immediately visible.

```gherkin
GIVEN I am an authenticated user viewing the task list with no manual sorting applied
WHEN the list is rendered
THEN tasks are ordered so that the most relevant tasks for "today" appear first
  AND the ordering is consistent across page reloads
```

**Acceptance Criteria:**

1. A default ordering is applied whenever the task list is displayed without explicit user sorting.
2. The ordering prioritizes tasks most relevant for the current day (the exact sorting criterion is to be defined by the team during refinement — explicitly deferred in PRD §3.3).
3. The ordering is applied consistently on both initial load and after CRUD operations.
4. The ordering works correctly regardless of which status filter is active.

> ⚠️ **GAP (Explicit in PRD §3.3)**: *"El criterio exacto de ordenación queda a decisión del equipo durante el refinamiento."* The PRD explicitly defers the ordering logic. The team must define it (e.g., overdue first, then by due date ascending, then by creation date). This US cannot be fully refined until that decision is made.

---

### US-12 — Empty State

**As an** authenticated user with no visible tasks, **I want to** see an invitation to create a task **so that** I understand what to do next.

```gherkin
GIVEN I am a new user with no tasks
WHEN I navigate to the task list
THEN I see an empty state message (no blank page or error)
  AND I see an invitation or call-to-action to create my first task

GIVEN I have tasks but all visible ones are hidden by the current filter
WHEN the filtered list is empty
THEN I see an empty state appropriate to the active filter (assumed)
  AND I can navigate to create a new task or clear the filter
```

**Acceptance Criteria:**

1. An empty state is shown whenever the task list has zero visible items.
2. The empty state includes a call-to-action to create a new task.
3. The empty state is shown for both: a brand-new account with no tasks, and a filter that returns zero results.
4. The empty state does not show an error or a broken UI — it is a deliberate, friendly state.

---

## 3.4 — Export

---

### US-13 — Export Tasks to CSV

**As an** authenticated user, **I want to** export my tasks to a CSV file **so that** I can keep a copy of my data or use it in other tools.

```gherkin
GIVEN I am an authenticated user with at least one task
WHEN I trigger the CSV export action
THEN a CSV file is downloaded to my device
  AND the file contains at minimum: title, description, status, and due date for each task
  AND all my tasks are included regardless of current filter (assumed)

GIVEN I am an authenticated user with no tasks
WHEN I trigger the CSV export action
THEN a CSV file is still downloaded (assumed) with only the header row
  OR the action is disabled when there are no tasks (assumed)
```

**Acceptance Criteria:**

1. The exported CSV contains at minimum four columns: title, description, status, due date.
2. All of the user's tasks are included in the export (not filtered by current view state) (assumed).
3. The CSV file is a standard format readable by common tools (Excel, Google Sheets) (assumed).
4. The export only contains the authenticated user's own tasks — never another user's data.
5. Empty optional fields (description, due date) are represented as empty cells, not as errors (assumed).

> ⚠️ **GAP**: The PRD does not define: (a) whether the export includes all tasks or only the currently filtered view; (b) the CSV column order or header names; (c) the date format used for the due date column; (d) the filename of the downloaded file. The team must specify these details.

---

## 3.5 — Google Calendar Sync

---

### US-14 — Connect Google Account (OAuth)

**As an** authenticated FlowSync user, **I want to** connect my Google account **so that** FlowSync can create and manage events in my Google Calendar.

```gherkin
GIVEN I am an authenticated user with no Google account connected
WHEN I initiate the "Connect Google" action
THEN I am redirected to Google's OAuth consent screen
  AND Google requests permissions to read and write my calendar
  AND after granting permission, I am redirected back to FlowSync (assumed)
  AND my Google connection status is shown as "connected" in FlowSync

GIVEN I am redirected back to FlowSync after granting Google permission
WHEN the OAuth flow completes successfully
THEN my Google OAuth token is stored securely in FlowSync
  AND existing tasks with due dates are queued for sync (assumed)

GIVEN I am on the Google OAuth consent screen
WHEN I deny the permission request
THEN I am redirected back to FlowSync without a connection being established
  AND FlowSync shows an appropriate message (assumed)
  AND no Google token is stored
```

**Acceptance Criteria:**

1. The OAuth flow uses Google's standard OAuth 2.0 authorization with calendar read/write scopes.
2. The Google access token is stored securely server-side (not exposed to the client) (NFR from §4).
3. After successful connection, the UI reflects the connected status.
4. Denying OAuth permissions returns the user to FlowSync without error and without storing any token.
5. A user can only connect their own Google account to their own FlowSync session.

> ⚠️ **GAP**: The PRD does not specify what happens to existing tasks with due dates when a user first connects Google — are they immediately synced to Google Calendar? The team must define the initial sync behavior.

---

### US-15 — Task with Due Date Appears as Calendar Event

**As an** authenticated user with Google Calendar connected, **I want** tasks with a due date to automatically appear as events in my Google Calendar **so that** I can see my tasks and calendar in one place.

```gherkin
GIVEN I have Google Calendar connected
WHEN I create a new task with a due date
THEN a corresponding event is created in my Google Calendar
  AND the event title reflects the task title (assumed)
  AND the event date corresponds to the task's due date

GIVEN I have Google Calendar connected
WHEN I create a new task WITHOUT a due date
THEN no event is created in Google Calendar
  AND the task only exists in FlowSync

GIVEN I have Google Calendar connected and an existing task without a due date
WHEN I edit the task and add a due date
THEN a new event is created in Google Calendar for that task
```

**Acceptance Criteria:**

1. Only tasks with a due date generate a Google Calendar event; tasks without a due date do not.
2. The calendar event is created in the user's primary Google Calendar (assumed).
3. The event title in Google Calendar matches the task title (assumed).
4. Adding a due date to a previously date-less task (via edit) creates a new calendar event.
5. The sync is one-directional in the MVP: **FlowSync → Google Calendar** (explicitly stated in PRD §3.5 note).

> ⚠️ **GAP**: The PRD does not define: (a) whether the event is an all-day event or a timed event; (b) if timed, what default time is used; (c) whether the task description is included in the event description. The team must resolve the timezone/time risk identified in §7 before implementation.

---

### US-16 — Update Task Date → Update Calendar Event

**As an** authenticated user with Google Calendar connected, **I want** changes to a task's due date to automatically update the corresponding calendar event **so that** my calendar always reflects the current state of my tasks.

```gherkin
GIVEN I have Google Calendar connected
  AND a task with a due date (and a corresponding calendar event)
WHEN I edit the task and change the due date to a new date
THEN the corresponding Google Calendar event is updated to the new date
  AND no duplicate event is created

GIVEN I have Google Calendar connected
  AND a task with a due date (and a corresponding calendar event)
WHEN I edit the task and remove the due date (set it to empty)
THEN the corresponding Google Calendar event is deleted
  AND the task remains in FlowSync without a due date
```

**Acceptance Criteria:**

1. Changing a task's due date updates — not deletes and recreates — the existing Google Calendar event (assumed — to preserve event integrity).
2. Removing a due date from a task results in deletion of the corresponding calendar event.
3. No duplicate events are created when a due date is changed.
4. The update in Google Calendar is reflected within a reasonable timeframe (assumed — effectively immediate under normal API conditions).
5. If the Google API fails during the update, the task change is still saved in FlowSync and the sync is retried later (covered in US-19).

---

### US-17 — Complete or Delete Task → Calendar Event Handling

**As an** authenticated user with Google Calendar connected, **I want** that when I complete or delete a task, the corresponding calendar event is handled appropriately **so that** my calendar doesn't show events for tasks I've already finished or removed.

```gherkin
GIVEN I have Google Calendar connected
  AND a task with a due date (and a corresponding calendar event)
WHEN I change the task status to "completed"
THEN the corresponding Google Calendar event is removed or marked as appropriate

GIVEN I have Google Calendar connected
  AND a task with a due date (and a corresponding calendar event)
WHEN I delete the task
THEN the corresponding Google Calendar event is deleted from Google Calendar
  AND the task is removed from FlowSync

GIVEN I have Google Calendar connected
  AND a task with a due date (and a corresponding calendar event)
WHEN I change the task status to "archived"
THEN [behavior is undefined — see gap below]
```

**Acceptance Criteria:**

1. Deleting a task deletes the corresponding Google Calendar event.
2. Completing a task (`pending` → `completed`) results in the corresponding Google Calendar event being removed or marked (exact behavior to be defined — see gap).
3. If no Google Calendar event exists for the task (task had no due date or Google was not connected), no Calendar action is attempted.
4. If the Google API is unavailable, the FlowSync operation (delete/complete) is still applied and the Calendar action is retried (covered in US-19).

> ⚠️ **GAP (Critical)**: The PRD states the event "se elimina **o se marca** según corresponda" but does **not** define: (a) whether completing a task deletes the event or marks it as completed/cancelled in Google Calendar; (b) what happens to the calendar event when a task is archived (not completed, not deleted). The team must explicitly define these two behaviors before refinement.

---

### US-18 — Disconnect Google Account

**As an** authenticated user with Google Calendar connected, **I want to** disconnect my Google account **so that** FlowSync stops syncing with my calendar.

```gherkin
GIVEN I have Google Calendar connected
WHEN I trigger the "Disconnect Google" action
THEN the Google OAuth token is revoked/removed from FlowSync
  AND FlowSync no longer creates, updates, or deletes events in Google Calendar
  AND all my existing tasks in FlowSync are preserved unchanged
  AND calendar events previously created by FlowSync remain in Google Calendar (assumed — FlowSync does not clean them up on disconnect)

GIVEN I have disconnected my Google account
WHEN I create or edit a task with a due date
THEN no sync attempt is made to Google Calendar
  AND no error is shown to the user (it simply behaves as if Google was never connected)
```

**Acceptance Criteria:**

1. Disconnecting removes the stored Google OAuth token from FlowSync permanently.
2. After disconnecting, no future sync operations are attempted.
3. All tasks created in FlowSync are preserved — disconnection does not delete or modify any task data.
4. Calendar events previously synced to Google Calendar are **not** deleted when disconnecting (explicitly stated in PRD §3.5).
5. The disconnect action is accessible from within the authenticated interface (assumed — in account/settings area).

> ⚠️ **GAP**: The PRD does not specify whether the token is also revoked with Google (i.e., the app's permissions are removed from the user's Google account) or only removed from FlowSync's database. The team must define this.

---

### US-19 — Handle Google API Errors Gracefully

**As an** authenticated user, **I want** FlowSync to handle Google API unavailability gracefully **so that** my tasks are always saved even when the sync temporarily fails.

```gherkin
GIVEN I have Google Calendar connected
WHEN I perform any task operation that triggers a sync (create, update, complete, delete)
  AND the Google Calendar API is unavailable or returns an error
THEN the task operation is saved successfully in FlowSync
  AND the user is NOT shown a blocking error (the action succeeds from the user's perspective) (assumed)
  AND the failed sync operation is queued for retry later (assumed)

GIVEN a sync operation previously failed and was queued for retry
WHEN the Google Calendar API becomes available again
THEN the queued sync operation is retried automatically
  AND upon success, the calendar event is created/updated/deleted as intended
```

**Acceptance Criteria:**

1. A Google API failure never causes a task CRUD operation to fail — the task is always saved in FlowSync regardless.
2. Failed sync operations are logged for observability and diagnostics (NFR from §4).
3. Failed sync operations are retried at a later time (the exact retry strategy — interval, max attempts — is to be defined by the team).
4. The user is informed in a non-blocking way if sync is degraded (assumed — exact UX to be defined).
5. The system handles both transient failures (API timeout) and persistent failures (invalid token) — the latter requires re-authentication flow (assumed).

> ⚠️ **GAP**: The PRD mentions "se reintenta más tarde" but does not define the retry strategy (number of retries, backoff policy, maximum retry window, or what happens after all retries are exhausted). This must be defined before implementation, especially given it is flagged as the highest technical risk in §7.

---

## 🚨 Summary of Identified Gaps

| # | Gap | Section | Impact |
|---|-----|---------|--------|
| G-01 | Session/token expiry duration not defined | §3.1 | Auth behavior unclear |
| G-02 | No account lockout / brute-force protection policy | §3.1 | Security risk |
| G-03 | Due date field: date-only vs date+time not specified | §3.2 / §7 | Blocks calendar sync design |
| G-04 | Delete task: confirmation dialog required? | §3.2 | UX decision |
| G-05 | Task status transition matrix not defined | §3.2 | Implementation ambiguity |
| G-06 | **Default ordering criterion explicitly deferred** | §3.3 | Cannot refine US-11 without this |
| G-07 | CSV export: all tasks vs. filtered view? Column format? Date format? Filename? | §3.4 | Implementation detail |
| G-08 | Initial sync behavior when first connecting Google | §3.5 | Missing sync scenario |
| G-09 | Calendar event format: all-day vs. timed? Default time? Description copied? | §3.5 / §7 | Timezone risk (explicitly flagged in §7) |
| G-10 | **Completing a task: event deleted or marked in Google Calendar?** | §3.5 | Critical sync behavior undefined |
| G-11 | **Archiving a task: what happens to the calendar event?** | §3.5 | Critical sync behavior undefined |
| G-12 | Disconnect Google: token also revoked with Google or only deleted locally? | §3.5 | Privacy/security implication |
| G-13 | Retry strategy for failed syncs: intervals, max retries, exhaustion behavior | §3.5 / §7 | Core resilience design |

---

> **Recommendation**: Gaps **G-06**, **G-10**, **G-11**, and **G-13** are the most blocking for development and should be resolved before sprint planning. Gap **G-03 / G-09** (timezone handling) aligns with the technical spike on Google Calendar sync recommended in §7 of the PRD and should be prioritized accordingly.
