# Week 1 — Day 4: MERN Architecture & StudyFlow Project Scoping

**Focus:** Problem Definition, Feature Specification, and MERN Stack Selection

## Objectives
- Define the main TR103 Summer Training capstone project: **StudyFlow (Student Task & Study Planner)**.
- Finalize functional requirements, user workflows, and technology choices.

## Work Completed
1. **Problem Statement & Scope**
   - Identified key student productivity pain points: scattered deadlines across assignments, exams, and projects, and lack of clear completion progress tracking.
   - Defined **StudyFlow** as a full-stack MERN web application for managing academic tasks with secure per-user accounts, category filtering, deadline tracking, and dashboard analytics.
2. **Core Feature List**
   - **Authentication & Account Lifecycle:** Email-verified registration, JWT login, password reset, profile updates, and secure account deletion.
   - **Task Management:** Create, edit, toggle completion, and delete tasks across four academic categories (`Assignments`, `Exams`, `Projects`, `Personal`).
   - **Dashboard Analytics:** Live totals (`total`, `pending`, `completed`), completion percentage progress, category breakdown, and search/status filtering.
3. **Technology Stack Decision**
   - **Frontend:** React 18, Vite 6, React Router, Lucide React icons, custom responsive CSS.
   - **Backend:** Node.js, Express 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv`.
   - **Database:** MongoDB (local development + MongoDB Atlas for cloud production).

## Key Takeaways
- Locking down a clear MVP feature scope and user journey early prevents feature creep during implementation.
- Designing with per-user data isolation from day one ensures security and multi-user readiness.
