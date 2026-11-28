# Week 3 — Day 1: React + Vite Frontend Setup, API Client & Auth Context

**Focus:** Client Scaffolding, Centralized Fetch Wrapper, and Persistent JWT State

## Objectives
- Initialize the React 18 + Vite 6 client application inside `frontend/`.
- Build the centralized API client (`src/api.js`) and global authentication context (`src/context/AuthContext.jsx`).

## Work Completed
1. **Frontend Initialization (`frontend/`)**
   - Configured `frontend/package.json` with `react`, `react-dom`, `react-router-dom`, `lucide-react`, `@vitejs/plugin-react`, and `vite`.
   - Set up `frontend/index.html`, `frontend/vite.config.js`, and `frontend/.env.example` (`VITE_API_URL=http://localhost:5000/api`).
2. **Centralized API Client (`frontend/src/api.js`)**
   - Built a clean `request()` helper that automatically attaches `Authorization: Bearer <token>` from `localStorage` and parses JSON error responses.
   - Exported typed helper methods for auth (`login`, `register`, `getMe`, `updateProfile`, `changePassword`, `forgotPassword`, `resetPassword`, `deleteAccount`) and tasks (`getTasks`, `getStats`, `createTask`, `updateTask`, `toggleTask`, `deleteTask`).
3. **Authentication Context (`frontend/src/context/AuthContext.jsx`)**
   - Created `AuthProvider` and `useAuth()` hook to restore user sessions on mount via `/api/auth/me`, store JWT tokens on login, and clear session state on logout.

## Key Takeaways
- Centralizing all `fetch` calls in `src/api.js` prevents repeated header/error boilerplate across pages and components.
- Restoring session state in `AuthContext` ensures page refreshes preserve the user's logged-in dashboard cleanly.
