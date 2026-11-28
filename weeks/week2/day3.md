# Week 2 — Day 3: Task CRUD Controllers, Filtering & Aggregation Stats

**Focus:** RESTful Task Endpoints, Query Filtering, and MongoDB Aggregation

## Objectives
- Implement all task CRUD operations and dashboard statistics endpoints.
- Enforce strict ownership checks and ObjectId validation on all task routes.

## Work Completed
1. **Task Controller (`backend/controllers/taskController.js`)**
   - Implemented `getTasks`: filters tasks by authenticated `req.user._id`, optional query parameters (`?status=pending|completed`, `?category=...`), and sorts by `{ completed: 1, deadline: 1, createdAt: -1 }`.
   - Implemented `getStats`: used `Promise.all` with `Task.countDocuments` (`total`, `completed`, `pending`) and `Task.aggregate` (`$match` + `$group` by `$category`) for dashboard metrics.
   - Implemented `createTask` with required title validation and optional deadline handling.
   - Implemented `updateTask` with an explicit field allowlist (`title`, `description`, `category`, `deadline`, `completed`), `runValidators: true`, and user-scoped query `{ _id, user: req.user._id }`.
   - Implemented `toggleTask` and `deleteTask` with `mongoose.Types.ObjectId.isValid` checks.
2. **Task Routes (`backend/routes/taskRoutes.js`)**
   - Mounted `GET /stats`, `GET /`, `POST /`, `PUT /:id`, `PATCH /:id/toggle`, and `DELETE /:id`.

## Key Takeaways
- Filtering updates via an explicit allowlist prevents mass-assignment vulnerabilities (such as modifying `user` ownership).
- Sorting pending tasks first and upcoming deadlines next surfaces urgent study items automatically.
