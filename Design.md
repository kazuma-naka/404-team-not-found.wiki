# Design

## User Stories & Acceptance

### Context
Save tasks and time for each course. Add a simple calendar view and a clean “Add Task” flow.

### Content
| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| US-01 | As a student, I can create an account with name & email so that my courses and tasks are saved. | Given I enter a non-empty name and a unique email, when I click **Login / Register**, then a user row is created, a session is saved, and I see **Welcome, <name>**. |
| US-02 | As a student, I can create courses so I can group tasks. | Given I click **Add Course**, when I provide a course name (required) and desc (optional), then the course appears in the list and is persisted. |
| US-03 | As a student, I can add tasks with a due date to a selected course. | Given a course is selected, when I click **Add Task** and provide name (required) and due date (optional, ISO), then the task appears under the course and is persisted. |
| US-04 | As a student, I can edit a course or task in a details pane. | When a course is selected, due date input is disabled; when a task is selected, due date input is enabled. Clicking **Save Changes** updates the correct record. |
| US-05 | As a student, I can delete a course or task with confirmation. | When I click **Delete**, a confirmation dialog appears. Accepting removes the item (deleting a course also deletes its tasks). |
| US-06 | As a student, I can view tasks in a simple calendar by month so I can see upcoming deadlines. | Given I open the Calendar, I can navigate months, and each day shows tasks due that date (click day → see task list). |
| US-07 | As a student, I can add a task directly from the calendar for a selected date. | From a day cell or day modal, I can click **Add Task**, prefilled with that date, and save it to a chosen course. |
| US-08 | As a student, I can use the app offline on desktop. | The app starts without internet; data is stored in `task_manager.db`. |

### Decisions (if any)
- Add calendar as a simple month grid (no external API) — owner: Kazuma, date: 2025‑10‑21
- Keep due date optional but validate ISO when present — owner: Kazuma, date: 2025‑10‑21

### Next Steps
- [ ] Build calendar UI skeleton (month header, weekday row, 6×7 grid) — owner: Kazuma, due: 2025‑10‑24
- [ ] Integrate tasks-by-date query and day click modal — owner: Kazuma, due: 2025‑10‑26

---

## Architecture & Components

### Context
Design the calendar and the add task page within the existing Tkinter + ttkbootstrap app layout.

### Content
**High-level flow**
```
App (ttk.Window)
 ├─ LoginFrame
 └─ TaskManagerFrame
     ├─ TopBar (Welcome, Logout)
     ├─ PanedWindow
     │   ├─ CoursesPane (Listbox + Add/Delete)
     │   ├─ TasksPane   (Listbox + Add/Delete)
     │   └─ DetailsPane (Name, Description, Due Date, Save)
     └─ CalendarPane (NEW)  ← toggled via a button/tab
```

**New Components**
- **CalendarPane** (LabelFrame: "Calendar")
  - Month navigation: ◀︎ **Prev** | **Month YYYY** | **Next** ▶︎
  - Weekday header (Mon–Sun)
  - 6×7 Day grid (buttons/labels). Each day shows up to N task titles (e.g., 1–2 lines, `…` if overflow); clicking a day opens a **Day Modal**.
- **Day Modal** (ttk.Toplevel)
  - Title: `YYYY‑MM‑DD`
  - List of tasks due that day (Listbox)
  - **Add Task** button → opens **Add Task Dialog** with date prefilled
- **Add Task Dialog** (Querybox sequence or a custom Toplevel)
  - Fields: Course (dropdown), Task Name (required), Description, Due Date (prefilled if from calendar)
  - **Save** → inserts into `TASK`

**Navigation**
- A **Toggle** button in `TaskManagerFrame` switches between `PanedWindow` (list+details) and `CalendarPane`.

### Decisions (if any)
- Implement CalendarPane without 3rd‑party calendar libs — owner: Kazuma, date: 2025‑10‑21
- Use existing `Querybox` for Add Task, fallback to custom Toplevel if multi-field UX needed — owner: Kazuma, date: 2025‑10‑21

### Next Steps
- [ ] Add **Calendar** button in TaskManagerFrame top bar to show/hide CalendarPane — owner: Kazuma, due: 2025‑10‑23
- [ ] Build Day Modal with task list + Add Task — owner: Kazuma, due: 2025‑10‑26

---

## Data & Content

### Context
Design the calendar and the add task page data interactions.

### Content
**Schema (unchanged)**
- `USER(id, name, email)`
- `COURSE(id, user_id, name, description)`
- `TASK(id, course_id, name, description, due_date)`

**Queries**
- **Tasks for selected course:**
  ```sql
  SELECT id, name, description, due_date FROM TASK WHERE course_id = ? ORDER BY due_date NULLS LAST, name;
  ```
- **Tasks by date (for calendar cell):**
  ```sql
  SELECT T.id, T.name, C.name AS course
  FROM TASK T JOIN COURSE C ON T.course_id = C.id
  WHERE T.due_date = ? AND C.user_id = ?
  ORDER BY T.name;
  ```
- **Tasks for a month range:**
  ```sql
  SELECT T.id, T.name, T.due_date
  FROM TASK T JOIN COURSE C ON T.course_id = C.id
  WHERE C.user_id = ? AND T.due_date BETWEEN ? AND ?
  ORDER BY T.due_date, T.name;
  ```

**Validation**
- Due date: if provided, must be ISO `YYYY‑MM‑DD` (use `datetime.date.fromisoformat`).

**Content presentation**
- Day cell shows up to 2 task names; if more, show `+N` indicator.
- Day Modal lists all tasks with course name → clicking opens edit in DetailsPane.

### Decisions (if any)
- Keep due_date as TEXT in ISO format to avoid timezone complexity — owner: Kazuma, date: 2025‑10‑21
- Add indices for performance on lookups — owner: Kazuma, date: 2025‑10‑21
  ```sql
  CREATE INDEX IF NOT EXISTS idx_course_user ON COURSE(user_id);
  CREATE INDEX IF NOT EXISTS idx_task_course ON TASK(course_id);
  CREATE INDEX IF NOT EXISTS idx_task_due_date ON TASK(due_date);
  ```

### Next Steps
- [ ] Implement month-range query and caching in memory for the visible month — owner: Kazuma, due: 2025‑10‑24
- [ ] Add `idx_task_due_date` index after table creation — owner: Kazuma, due: 2025‑10‑23

---

## Risks & Constraints

### Context
Can only be accessed on desktop.

### Content
- Offline‑first: doesn’t need internet; all data local in SQLite.
- Desktop‑only (Tkinter). Mobile/tablet not targeted.
- Single‑user per machine (session file), no multi-account concurrency.
- No cloud sync/backups by default.

### Decisions (if any)
- Stay offline/local for v0.x; revisit sync in v1.0 — owner: Kazuma, date: 2025‑10‑21

### Next Steps
- [ ] Add “Export to CSV” for manual backup — owner: Kazuma, due: 2025‑10‑28
- [ ] Document recovery/reset steps in README — owner: Kazuma, due: 2025‑10‑22

