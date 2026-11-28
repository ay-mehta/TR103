# Week 3 — Day 2: StudyFlow Dashboard Shell, Sidebar & Responsive Styling

**Focus:** Application Shell, Category Sidebar, Stats Overview, and Custom CSS

## Objectives
- Build the main StudyFlow dashboard interface in `frontend/src/App.jsx`.
- Craft a responsive, clean UI layout in `frontend/src/styles.css`.

## Work Completed
1. **Dashboard Layout (`frontend/src/App.jsx`)**
   - Built the `app-shell` layout with a persistent left sidebar (`studyflow` brand mark with `BookOpen` icon, `WORKSPACE` link, and interactive `CATEGORIES` filter buttons for `Assignments`, `Exams`, `Projects`, `Personal`).
   - Added a `topbar` displaying the current formatted date, user avatar initial, display name, profile navigation button, and logout button.
   - Implemented client-side memoized filtering (`useMemo`) combining status tabs (`All tasks`, `Pending`, `Completed`), active category selection, and real-time search across task titles and descriptions.
   - Computed live completion progress percentage from `/api/tasks/stats`.
2. **Responsive Styling (`frontend/src/styles.css`)**
   - Styled the sidebar, topbar, stats summary cards, task list grid, and mobile-friendly breakpoints using plain CSS variables and flexbox/grid layouts.

## Key Takeaways
- Combining `Promise.all([api.getTasks(), api.getStats()])` in a single `refresh()` callback keeps the task list and progress counters synchronized after every mutation.
- Using `useMemo` for search, tab, and category filters provides instant UI responsiveness without extra API calls.
