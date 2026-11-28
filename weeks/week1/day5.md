# Week 1 — Day 5: System Design, Data Modeling & Project Scaffolding

**Focus:** Database Schema Design, API Contract Planning, and Monorepo Structure

## Objectives
- Design the MongoDB document schemas and REST API route map for StudyFlow.
- Scaffold the project directory structure inside `project/student-task-study-planner/`.

## Work Completed
1. **Data Modeling**
   - Designed the **`User`** schema: `name`, `email` (unique, lowercase, regex-validated), `password`, `isVerified`, and time-bound security token fields for email verification, password reset, and account deletion.
   - Designed the **`Task`** schema: `user` (`ObjectId` reference to `User`), `title`, `description`, `category` enum (`Assignments`, `Exams`, `Projects`, `Personal`), `deadline`, `completed` boolean, and automatic `timestamps`.
2. **REST API Contract**
   - Mapped `/api/health` for uptime and database connectivity checks.
   - Mapped `/api/auth/*` routes for registration, email verification, login, profile management, password recovery, and account deletion.
   - Mapped `/api/tasks/*` routes (`GET /`, `GET /stats`, `POST /`, `PUT /:id`, `PATCH /:id/toggle`, `DELETE /:id`).
3. **Repository Scaffolding**
   - Created `project/student-task-study-planner/student-task-study-planner/` with separate `backend/` and `frontend/` directories, `.gitignore` rules protecting `.env` and `node_modules`, and initial `README.md` documentation.

## Key Takeaways
- Defining the API contract and Mongoose schemas before writing controllers makes frontend-backend integration seamless.
- Keeping `.env.example` templates while git-ignoring `.env` files protects database and JWT secrets from accidental commits.
