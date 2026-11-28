# Week 2 — Day 5: Profile Management, Password Recovery & API Verification

**Focus:** Account Self-Service Endpoints, Email Service Scaffolding, and Endpoint Testing

## Objectives
- Complete backend endpoints for profile editing, password changes, and forgot/reset password flows.
- Set up initial transactional email helpers and verify all API routes locally.

## Work Completed
1. **Profile & Password Management (`authController.js`, `authRoutes.js`)**
   - Implemented `GET /api/auth/profile` and `PUT /api/auth/profile` to retrieve and update a student's display name.
   - Implemented `PUT /api/auth/change-password` requiring current password verification via `user.matchPassword` before hashing and saving the new password.
   - Implemented `POST /api/auth/forgot-password` and `POST /api/auth/reset-password` using time-limited reset tokens stored on the `User` document.
2. **Email Transport Foundation (`backend/utils/emailService.js`)**
   - Built initial Nodemailer SMTP helpers for dispatching HTML verification and password reset emails during local development.
3. **Local Backend Testing**
   - Verified `GET /api/health`, auth registration/login flows, JWT-protected task CRUD operations, and invalid-ID/unauthorized error responses against local MongoDB.

## Key Takeaways
- Testing every protected route with both valid and missing/invalid JWTs confirms authentication boundaries before building the frontend.
- Separating email formatting and transport into `emailService.js` keeps `authController.js` focused on business logic.
