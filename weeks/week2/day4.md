# Week 2 — Day 4: JWT Authentication Middleware & Core Auth Endpoints

**Focus:** Stateless JWT Security, Registration, Login, and Protected Routes

## Objectives
- Build JWT authentication middleware to protect `/api/tasks` and private `/api/auth` routes.
- Implement user registration, login, and session verification endpoints.

## Work Completed
1. **Auth Middleware (`backend/middleware/authMiddleware.js`)**
   - Implemented `protect`: extracts `Bearer <token>` from the `Authorization` header, verifies it with `jsonwebtoken`, loads the user (excluding `password`), and attaches `req.user`.
   - Implemented `optionalProtect`: attaches `req.user` when a valid token is present without blocking unauthenticated requests (useful for standalone verification/deletion flows).
2. **Core Auth Flows (`backend/controllers/authController.js`, `backend/routes/authRoutes.js`)**
   - Built `login` (validates email/password, checks verification status, returns signed JWT + sanitized user payload) and `getMe`.
   - Secured all `/api/tasks` routes with `router.use(protect)` so users can only view and modify their own tasks.
   - Built initial `register` and email verification token handling, generating 24-hour verification tokens.

## Key Takeaways
- Stripping sensitive fields (`password`, security tokens) before sending user objects in API responses prevents accidental data leaks.
- Applying `router.use(protect)` at the task router level guarantees no task endpoint is accidentally left public.
