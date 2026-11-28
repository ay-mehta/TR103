# Week 3 — Day 3: Task Form Modal & Interactive Task Cards

**Focus:** Component Reusability, CRUD UI Flows, and Optimistic Feedback

## Objectives
- Build dedicated components for creating/editing tasks (`TaskForm.jsx`) and rendering individual tasks (`TaskCard.jsx`).
- Connect all frontend task interactions to the Express/MongoDB backend.

## Work Completed
1. **Task Form Component (`frontend/src/components/TaskForm.jsx`)**
   - Built a modal/form interface supporting both **Create Task** and **Edit Task** modes (`editing` prop pre-populates existing values).
   - Added controlled inputs for `title`, `description`, `category` (`Assignments`, `Exams`, `Projects`, `Personal`), and `deadline` date picker with saving/disabled states to prevent duplicate submissions.
2. **Task Card Component (`frontend/src/components/TaskCard.jsx`)**
   - Displayed task title, description, category badge, formatted deadline status, and completion state.
   - Wired interactive actions for **Toggle Complete** (`PATCH /api/tasks/:id/toggle`), **Edit** (opens `TaskForm` pre-filled), and **Delete** (confirmation prompt + `DELETE /api/tasks/:id`).
3. **End-to-End Local CRUD Verification**
   - Verified creating, editing, toggling, filtering, searching, and deleting tasks across the browser UI and persisted MongoDB documents.

## Key Takeaways
- Reusing a single `TaskForm` component for both create and edit workflows avoids duplicated form state and validation code.
- Disabling submit buttons while `saving` is `true` protects against accidental double-POSTs.
