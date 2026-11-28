# Week 3 — Day 4: Authentication Pages, Protected Routes & Profile Management

**Focus:** React Router Guards, Auth Forms, Password Reset, and Profile Settings

## Objectives
- Implement user-facing pages for Login, Signup, Forgot Password, Reset Password, and Profile management.
- Guard dashboard and profile routes using `Protected` route wrappers.

## Work Completed
1. **Auth & Recovery Pages (`frontend/src/pages/`)**
   - Built `Login.jsx` with email/password validation, error banners, and redirect into the dashboard.
   - Built `Signup.jsx` and `ForgotPassword.jsx` with clear status feedback and email instructions.
   - Built `ResetPassword.jsx` reading the `?token=` query parameter to allow users to set a new password securely.
2. **Profile Management (`frontend/src/pages/Profile.jsx`)**
   - Enabled authenticated users to view account details, update their display name (`PUT /api/auth/profile`), and change their password (`PUT /api/auth/change-password`).
3. **Routing (`frontend/src/App.jsx`)**
   - Configured `react-router-dom` `<Routes>` with `Protected` wrapper redirecting unauthenticated users safely.

## Key Takeaways
- Separating auth pages into `src/pages/` keeps `App.jsx` clean and focused on routing and dashboard orchestration.
- Clear loading spinners (`loader`) during initial `/api/auth/me` verification prevent flash-of-login-screen artifacts.
