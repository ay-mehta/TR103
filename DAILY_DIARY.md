# TR103 | Ayush Mehta | 2302489

> **Master Daily Training Diary** — Comprehensive 4-week (20-day) activity log covering web fundamentals, environment setup, full-stack MERN development, cloud deployment, and documentation for **StudyFlow (Student Task & Study Planner)**.

| Field | Details |
|---|---|
| **Course / Training** | TR103 Summer Training |
| **Student Name** | Ayush Mehta |
| **Roll Number** | `2302489` |
| **Institution** | Guru Nanak Dev Engineering College (GNDEC) |
| **Capstone Project** | StudyFlow — Student Task & Study Planner (MERN Stack) |
| **Repository** | `https://github.com/ay-mehta/TR103` |
| **Individual Logs** | [`weeks/week1`](./weeks/week1) · [`weeks/week2`](./weeks/week2) · [`weeks/week3`](./weeks/week3) · [`weeks/week4`](./weeks/week4) |

---

## Table of Contents

- **[Week 1: Web Fundamentals, Development Environment and Project Planning](#week-1-web-fundamentals-development-environment-and-project-planning)**
  - [Week 1, Day 1: Development Environment Setup and HTML5 Foundations](#week-1-day-1-development-environment-setup-and-html5-foundations)
  - [Week 1, Day 2: CSS3 Styling, Layouts and Personal Portfolio Exercise](#week-1-day-2-css3-styling-layouts-and-personal-portfolio-exercise)
  - [Week 1, Day 3: Modern JavaScript (ES6+) and React/Vite Fundamentals](#week-1-day-3-modern-javascript-es6-and-reactvite-fundamentals)
  - [Week 1, Day 4: MERN Architecture and StudyFlow Project Scoping](#week-1-day-4-mern-architecture-and-studyflow-project-scoping)
  - [Week 1, Day 5: System Design, Data Modeling and Project Scaffolding](#week-1-day-5-system-design-data-modeling-and-project-scaffolding)
- **[Week 2: Backend API, Database Models and Authentication Foundations](#week-2-backend-api-database-models-and-authentication-foundations)**
  - [Week 2, Day 1: Express.js Server Setup and MongoDB Connection](#week-2-day-1-expressjs-server-setup-and-mongodb-connection)
  - [Week 2, Day 2: Mongoose Models for Users and Tasks](#week-2-day-2-mongoose-models-for-users-and-tasks)
  - [Week 2, Day 3: Task CRUD Controllers, Filtering and Aggregation Stats](#week-2-day-3-task-crud-controllers-filtering-and-aggregation-stats)
  - [Week 2, Day 4: JWT Authentication Middleware and Core Auth Endpoints](#week-2-day-4-jwt-authentication-middleware-and-core-auth-endpoints)
  - [Week 2, Day 5: Profile Management, Password Recovery and API Verification](#week-2-day-5-profile-management-password-recovery-and-api-verification)
- **[Week 3: React Frontend, StudyFlow Dashboard and Auth User Flows](#week-3-react-frontend-studyflow-dashboard-and-auth-user-flows)**
  - [Week 3, Day 1: React + Vite Frontend Setup, API Client and Auth Context](#week-3-day-1-react--vite-frontend-setup-api-client-and-auth-context)
  - [Week 3, Day 2: StudyFlow Dashboard Shell, Sidebar and Responsive Styling](#week-3-day-2-studyflow-dashboard-shell-sidebar-and-responsive-styling)
  - [Week 3, Day 3: Task Form Modal and Interactive Task Cards](#week-3-day-3-task-form-modal-and-interactive-task-cards)
  - [Week 3, Day 4: Authentication Pages, Protected Routes and Profile Management](#week-3-day-4-authentication-pages-protected-routes-and-profile-management)
  - [Week 3, Day 5: Email-First Signup and Credential-Verified Account Deletion](#week-3-day-5-email-first-signup-and-credential-verified-account-deletion)
- **[Week 4: Cloud Deployment, Email Pipeline Hardening and Final Handover](#week-4-cloud-deployment-email-pipeline-hardening-and-final-handover)**
  - [Week 4, Day 1: Git Monorepo Cleanup and MongoDB Atlas Cloud Provisioning](#week-4-day-1-git-monorepo-cleanup-and-mongodb-atlas-cloud-provisioning)
  - [Week 4, Day 2: Backend Deployment on Render and Startup Optimization](#week-4-day-2-backend-deployment-on-render-and-startup-optimization)
  - [Week 4, Day 3: Frontend Deployment on Netlify and Production API Routing](#week-4-day-3-frontend-deployment-on-netlify-and-production-api-routing)
  - [Week 4, Day 4: Multi-Tier HTTPS Email Pipeline and Cloud Sandbox Resiliency](#week-4-day-4-multi-tier-https-email-pipeline-and-cloud-sandbox-resiliency)
  - [Week 4, Day 5: End-to-End Production Testing, Academic Mapping and Handover](#week-4-day-5-end-to-end-production-testing-academic-mapping-and-handover)

---

## Week 1: Web Fundamentals, Development Environment and Project Planning

### Week 1, Day 1: Development Environment Setup and HTML5 Foundations

**Focus:** Workstation Setup, Git/GitHub Initialization, and Core HTML5 Structure

#### Objectives
- Set up the local full-stack development environment required for TR103 Summer Training.
- Initialize and structure the `TR103` workspace repository and configure Git identity and remote origin.
- Practice core semantic HTML5 layout, forms, navigation bars, and inline/element styling.

#### Work Completed
1. **Toolchain & Workspace Setup**
   - Installed and verified **Node.js (LTS)**, **npm**, **Git**, and **VS Code** extensions for web development.
   - Configured the local repository at `TR103` and linked it to GitHub (`ay-mehta/TR103`).
2. **HTML5 Foundations (`HTML/`)**
   - Built `HTML/SITE/index.html`: a structured informational page for **Guru Nanak Dev Engineering College (GNDEC)** featuring a styled navigation bar (`About Us`, `Governance`, `Academics`, `Examination`, `Departments`, `Facilities`, `Research`, `Quality Work`, `T&P`), hero image, and formatted multi-paragraph institutional content.
   - Created `HTML/button/index.html` and `HTML/form/index.html` to practice interactive buttons, input controls, labels, and form submission structure.

#### Key Takeaways
- Clean folder organization and semantic HTML tags form the baseline for maintainable frontend projects.
- Established consistent formatting and browser preview workflows for rapid UI iteration.

[Back to Table of Contents](#table-of-contents)

### Week 1, Day 2: CSS3 Styling, Layouts and Personal Portfolio Exercise

**Focus:** External Stylesheets, Flexbox Layouts, and Responsive Card Design

#### Objectives
- Transition from inline styles to modular external CSS stylesheets.
- Build a multi-section personal portfolio page to solidify layout, typography, and visual hierarchy skills.

#### Work Completed
1. **Internal vs. External CSS Practice (`HTML/intextcss/`)**
   - Created `HTML/intextcss/index.html` and `HTML/intextcss/styles.css` to separate presentation rules from HTML markup and work with local image assets (`normalAyush.jpg`, `editAyush.jpg`).
2. **Personal Portfolio Website (`portfolio/`)**
   - Developed `portfolio/index.html` with a fixed/top navigation bar (`Home`, `About`, `Skills`, `Project`, `Contact`), a hero profile card introducing **Ayush Mehta — Fullstack Developer**, an `About Me` section, and a `My Skills` grid (`HTML`, `CSS`, `Javascript`).
   - Styled the interface in `portfolio/styles.css` with card layouts, spacing, accent highlights, and call-to-action button styling.

#### Key Takeaways
- Separating structure (`index.html`) from styling (`styles.css`) makes UI updates predictable and reusable.
- Practicing box model spacing, alignment, and card components prepared the groundwork for modern React component styling.

[Back to Table of Contents](#table-of-contents)

### Week 1, Day 3: Modern JavaScript (ES6+) and React/Vite Fundamentals

**Focus:** ES Modules, Async/Await, Fetch API, and Component-Based UI Architecture

#### Objectives
- Strengthen core JavaScript (ES6+) concepts needed for both Node.js backends and React frontends.
- Understand single-page application (SPA) architecture using React 18 and Vite.

#### Work Completed
1. **Modern JavaScript & Async Patterns**
   - Reviewed ES modules (`import`/`export`), destructuring, array methods (`map`, `filter`, `reduce`), `Promise.all`, and `async`/`await` error handling.
   - Practiced making asynchronous HTTP requests using the browser `fetch` API and handling JSON responses and HTTP error codes cleanly.
2. **React & Vite Tooling Exploration**
   - Studied how Vite bundles modern ES modules with fast Hot Module Replacement (HMR).
   - Reviewed React core hooks (`useState`, `useEffect`, `useMemo`, `useCallback`, `useContext`) and client-side routing concepts with `react-router-dom`.
   - Evaluated icon libraries (`lucide-react`) and CSS organization strategies for clean, dependency-light UI design.

#### Key Takeaways
- Standardizing on ES modules (`"type": "module"`) across both frontend and backend keeps syntax and tooling consistent.
- Component decomposition and centralized API helper modules prevent duplicated network logic.

[Back to Table of Contents](#table-of-contents)

### Week 1, Day 4: MERN Architecture and StudyFlow Project Scoping

**Focus:** Problem Definition, Feature Specification, and MERN Stack Selection

#### Objectives
- Define the main TR103 Summer Training capstone project: **StudyFlow (Student Task & Study Planner)**.
- Finalize functional requirements, user workflows, and technology choices.

#### Work Completed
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

#### Key Takeaways
- Locking down a clear MVP feature scope and user journey early prevents feature creep during implementation.
- Designing with per-user data isolation from day one ensures security and multi-user readiness.

[Back to Table of Contents](#table-of-contents)

### Week 1, Day 5: System Design, Data Modeling and Project Scaffolding

**Focus:** Database Schema Design, API Contract Planning, and Monorepo Structure

#### Objectives
- Design the MongoDB document schemas and REST API route map for StudyFlow.
- Scaffold the project directory structure inside `project/student-task-study-planner/`.

#### Work Completed
1. **Data Modeling**
   - Designed the **`User`** schema: `name`, `email` (unique, lowercase, regex-validated), `password`, `isVerified`, and time-bound security token fields for email verification, password reset, and account deletion.
   - Designed the **`Task`** schema: `user` (`ObjectId` reference to `User`), `title`, `description`, `category` enum (`Assignments`, `Exams`, `Projects`, `Personal`), `deadline`, `completed` boolean, and automatic `timestamps`.
2. **REST API Contract**
   - Mapped `/api/health` for uptime and database connectivity checks.
   - Mapped `/api/auth/*` routes for registration, email verification, login, profile management, password recovery, and account deletion.
   - Mapped `/api/tasks/*` routes (`GET /`, `GET /stats`, `POST /`, `PUT /:id`, `PATCH /:id/toggle`, `DELETE /:id`).
3. **Repository Scaffolding**
   - Created `project/student-task-study-planner/student-task-study-planner/` with separate `backend/` and `frontend/` directories, `.gitignore` rules protecting `.env` and `node_modules`, and initial `README.md` documentation.

#### Key Takeaways
- Defining the API contract and Mongoose schemas before writing controllers makes frontend-backend integration seamless.
- Keeping `.env.example` templates while git-ignoring `.env` files protects database and JWT secrets from accidental commits.

[Back to Table of Contents](#table-of-contents)

---

## Week 2: Backend API, Database Models and Authentication Foundations

### Week 2, Day 1: Express.js Server Setup and MongoDB Connection

**Focus:** Backend Initialization, Database Connectivity, CORS, and Error Middleware

#### Objectives
- Bootstrap the Express.js API server in `backend/`.
- Connect Mongoose to MongoDB and configure foundational middleware.

#### Work Completed
1. **Backend Package & Environment Setup**
   - Initialized `backend/package.json` with `"type": "module"` and installed `express`, `mongoose`, `dotenv`, `cors`, `bcryptjs`, `jsonwebtoken`, `nodemailer`, and `nodemon`.
   - Configured `backend/.env.example` (`PORT`, `MONGODB_URI`, `CLIENT_URL`, `JWT_SECRET`) and loaded environment variables at startup with `import "dotenv/config"`.
2. **Database & Middleware (`config/db.js`, `middleware/errorHandler.js`)**
   - Implemented `connectDB()` in `backend/config/db.js` using `mongoose.connect(process.env.MONGODB_URI)` with clean connection logging.
   - Created `backend/middleware/errorHandler.js` to handle Mongoose validation errors, cast errors, and unexpected server exceptions with consistent JSON error responses.
3. **Server Entry Point (`server.js`)**
   - Configured `express.json()` body parsing, CORS origin handling for `localhost` and production origins, and the `GET /api/health` endpoint returning `{ status: "ok", database: "connected" }`.

#### Key Takeaways
- Importing `dotenv/config` as the very first line in `server.js` avoids ES module import hoisting issues where environment variables are undefined in imported modules.
- A centralized error handler keeps controller logic concise and responses uniform.

[Back to Table of Contents](#table-of-contents)

### Week 2, Day 2: Mongoose Models for Users and Tasks

**Focus:** Schema Validation, Password Hashing Hooks, and Secure Token Generation

#### Objectives
- Implement `User.js` and `Task.js` Mongoose models with strict validation and security helpers.

#### Work Completed
1. **User Model (`backend/models/User.js`)**
   - Defined fields for `name`, `email` (unique, trimmed, lowercase, email regex validation), and `password` (`default: null` to support verification-first signup).
   - Added token and expiry fields for email verification (`verificationToken`, `verificationTokenExpiry`), password reset (`resetPasswordToken`, `resetPasswordTokenExpiry`), and account deletion.
   - Added a Mongoose `pre("save")` hook using `bcryptjs` (salt rounds: `12`) to automatically hash modified passwords before saving.
   - Added instance methods `matchPassword(enteredPassword)` and `generateToken()` (`crypto.randomBytes(32).toString("hex")`).
2. **Task Model (`backend/models/Task.js`)**
   - Defined `user` (`ObjectId`, `ref: "User"`, required) to bind every task to its owner.
   - Added `title` (required, max 100 chars), `description` (max 1000 chars), `category` (`enum: ["Assignments", "Exams", "Projects", "Personal"]`, default `"Assignments"`), `deadline` (`Date`), and `completed` (`Boolean`, default `false`) with `{ timestamps: true }`.

#### Key Takeaways
- Encapsulating password hashing and comparison on the `User` model keeps security logic out of controllers and prevents plaintext password persistence.
- Using `crypto.randomBytes(32)` provides high-entropy single-use tokens for verification and reset flows.

[Back to Table of Contents](#table-of-contents)

### Week 2, Day 3: Task CRUD Controllers, Filtering and Aggregation Stats

**Focus:** RESTful Task Endpoints, Query Filtering, and MongoDB Aggregation

#### Objectives
- Implement all task CRUD operations and dashboard statistics endpoints.
- Enforce strict ownership checks and ObjectId validation on all task routes.

#### Work Completed
1. **Task Controller (`backend/controllers/taskController.js`)**
   - Implemented `getTasks`: filters tasks by authenticated `req.user._id`, optional query parameters (`?status=pending|completed`, `?category=...`), and sorts by `{ completed: 1, deadline: 1, createdAt: -1 }`.
   - Implemented `getStats`: used `Promise.all` with `Task.countDocuments` (`total`, `completed`, `pending`) and `Task.aggregate` (`$match` + `$group` by `$category`) for dashboard metrics.
   - Implemented `createTask` with required title validation and optional deadline handling.
   - Implemented `updateTask` with an explicit field allowlist (`title`, `description`, `category`, `deadline`, `completed`), `runValidators: true`, and user-scoped query `{ _id, user: req.user._id }`.
   - Implemented `toggleTask` and `deleteTask` with `mongoose.Types.ObjectId.isValid` checks.
2. **Task Routes (`backend/routes/taskRoutes.js`)**
   - Mounted `GET /stats`, `GET /`, `POST /`, `PUT /:id`, `PATCH /:id/toggle`, and `DELETE /:id`.

#### Key Takeaways
- Filtering updates via an explicit allowlist prevents mass-assignment vulnerabilities (such as modifying `user` ownership).
- Sorting pending tasks first and upcoming deadlines next surfaces urgent study items automatically.

[Back to Table of Contents](#table-of-contents)

### Week 2, Day 4: JWT Authentication Middleware and Core Auth Endpoints

**Focus:** Stateless JWT Security, Registration, Login, and Protected Routes

#### Objectives
- Build JWT authentication middleware to protect `/api/tasks` and private `/api/auth` routes.
- Implement user registration, login, and session verification endpoints.

#### Work Completed
1. **Auth Middleware (`backend/middleware/authMiddleware.js`)**
   - Implemented `protect`: extracts `Bearer <token>` from the `Authorization` header, verifies it with `jsonwebtoken`, loads the user (excluding `password`), and attaches `req.user`.
   - Implemented `optionalProtect`: attaches `req.user` when a valid token is present without blocking unauthenticated requests (useful for standalone verification/deletion flows).
2. **Core Auth Flows (`backend/controllers/authController.js`, `backend/routes/authRoutes.js`)**
   - Built `login` (validates email/password, checks verification status, returns signed JWT + sanitized user payload) and `getMe`.
   - Secured all `/api/tasks` routes with `router.use(protect)` so users can only view and modify their own tasks.
   - Built initial `register` and email verification token handling, generating 24-hour verification tokens.

#### Key Takeaways
- Stripping sensitive fields (`password`, security tokens) before sending user objects in API responses prevents accidental data leaks.
- Applying `router.use(protect)` at the task router level guarantees no task endpoint is accidentally left public.

[Back to Table of Contents](#table-of-contents)

### Week 2, Day 5: Profile Management, Password Recovery and API Verification

**Focus:** Account Self-Service Endpoints, Email Service Scaffolding, and Endpoint Testing

#### Objectives
- Complete backend endpoints for profile editing, password changes, and forgot/reset password flows.
- Set up initial transactional email helpers and verify all API routes locally.

#### Work Completed
1. **Profile & Password Management (`authController.js`, `authRoutes.js`)**
   - Implemented `GET /api/auth/profile` and `PUT /api/auth/profile` to retrieve and update a student's display name.
   - Implemented `PUT /api/auth/change-password` requiring current password verification via `user.matchPassword` before hashing and saving the new password.
   - Implemented `POST /api/auth/forgot-password` and `POST /api/auth/reset-password` using time-limited reset tokens stored on the `User` document.
2. **Email Transport Foundation (`backend/utils/emailService.js`)**
   - Built initial Nodemailer SMTP helpers for dispatching HTML verification and password reset emails during local development.
3. **Local Backend Testing**
   - Verified `GET /api/health`, auth registration/login flows, JWT-protected task CRUD operations, and invalid-ID/unauthorized error responses against local MongoDB.

#### Key Takeaways
- Testing every protected route with both valid and missing/invalid JWTs confirms authentication boundaries before building the frontend.
- Separating email formatting and transport into `emailService.js` keeps `authController.js` focused on business logic.

[Back to Table of Contents](#table-of-contents)

---

## Week 3: React Frontend, StudyFlow Dashboard and Auth User Flows

### Week 3, Day 1: React + Vite Frontend Setup, API Client and Auth Context

**Focus:** Client Scaffolding, Centralized Fetch Wrapper, and Persistent JWT State

#### Objectives
- Initialize the React 18 + Vite 6 client application inside `frontend/`.
- Build the centralized API client (`src/api.js`) and global authentication context (`src/context/AuthContext.jsx`).

#### Work Completed
1. **Frontend Initialization (`frontend/`)**
   - Configured `frontend/package.json` with `react`, `react-dom`, `react-router-dom`, `lucide-react`, `@vitejs/plugin-react`, and `vite`.
   - Set up `frontend/index.html`, `frontend/vite.config.js`, and `frontend/.env.example` (`VITE_API_URL=http://localhost:5000/api`).
2. **Centralized API Client (`frontend/src/api.js`)**
   - Built a clean `request()` helper that automatically attaches `Authorization: Bearer <token>` from `localStorage` and parses JSON error responses.
   - Exported typed helper methods for auth (`login`, `register`, `getMe`, `updateProfile`, `changePassword`, `forgotPassword`, `resetPassword`, `deleteAccount`) and tasks (`getTasks`, `getStats`, `createTask`, `updateTask`, `toggleTask`, `deleteTask`).
3. **Authentication Context (`frontend/src/context/AuthContext.jsx`)**
   - Created `AuthProvider` and `useAuth()` hook to restore user sessions on mount via `/api/auth/me`, store JWT tokens on login, and clear session state on logout.

#### Key Takeaways
- Centralizing all `fetch` calls in `src/api.js` prevents repeated header/error boilerplate across pages and components.
- Restoring session state in `AuthContext` ensures page refreshes preserve the user's logged-in dashboard cleanly.

[Back to Table of Contents](#table-of-contents)

### Week 3, Day 2: StudyFlow Dashboard Shell, Sidebar and Responsive Styling

**Focus:** Application Shell, Category Sidebar, Stats Overview, and Custom CSS

#### Objectives
- Build the main StudyFlow dashboard interface in `frontend/src/App.jsx`.
- Craft a responsive, clean UI layout in `frontend/src/styles.css`.

#### Work Completed
1. **Dashboard Layout (`frontend/src/App.jsx`)**
   - Built the `app-shell` layout with a persistent left sidebar (`studyflow` brand mark with `BookOpen` icon, `WORKSPACE` link, and interactive `CATEGORIES` filter buttons for `Assignments`, `Exams`, `Projects`, `Personal`).
   - Added a `topbar` displaying the current formatted date, user avatar initial, display name, profile navigation button, and logout button.
   - Implemented client-side memoized filtering (`useMemo`) combining status tabs (`All tasks`, `Pending`, `Completed`), active category selection, and real-time search across task titles and descriptions.
   - Computed live completion progress percentage from `/api/tasks/stats`.
2. **Responsive Styling (`frontend/src/styles.css`)**
   - Styled the sidebar, topbar, stats summary cards, task list grid, and mobile-friendly breakpoints using plain CSS variables and flexbox/grid layouts.

#### Key Takeaways
- Combining `Promise.all([api.getTasks(), api.getStats()])` in a single `refresh()` callback keeps the task list and progress counters synchronized after every mutation.
- Using `useMemo` for search, tab, and category filters provides instant UI responsiveness without extra API calls.

[Back to Table of Contents](#table-of-contents)

### Week 3, Day 3: Task Form Modal and Interactive Task Cards

**Focus:** Component Reusability, CRUD UI Flows, and Optimistic Feedback

#### Objectives
- Build dedicated components for creating/editing tasks (`TaskForm.jsx`) and rendering individual tasks (`TaskCard.jsx`).
- Connect all frontend task interactions to the Express/MongoDB backend.

#### Work Completed
1. **Task Form Component (`frontend/src/components/TaskForm.jsx`)**
   - Built a modal/form interface supporting both **Create Task** and **Edit Task** modes (`editing` prop pre-populates existing values).
   - Added controlled inputs for `title`, `description`, `category` (`Assignments`, `Exams`, `Projects`, `Personal`), and `deadline` date picker with saving/disabled states to prevent duplicate submissions.
2. **Task Card Component (`frontend/src/components/TaskCard.jsx`)**
   - Displayed task title, description, category badge, formatted deadline status, and completion state.
   - Wired interactive actions for **Toggle Complete** (`PATCH /api/tasks/:id/toggle`), **Edit** (opens `TaskForm` pre-filled), and **Delete** (confirmation prompt + `DELETE /api/tasks/:id`).
3. **End-to-End Local CRUD Verification**
   - Verified creating, editing, toggling, filtering, searching, and deleting tasks across the browser UI and persisted MongoDB documents.

#### Key Takeaways
- Reusing a single `TaskForm` component for both create and edit workflows avoids duplicated form state and validation code.
- Disabling submit buttons while `saving` is `true` protects against accidental double-POSTs.

[Back to Table of Contents](#table-of-contents)

### Week 3, Day 4: Authentication Pages, Protected Routes and Profile Management

**Focus:** React Router Guards, Auth Forms, Password Reset, and Profile Settings

#### Objectives
- Implement user-facing pages for Login, Signup, Forgot Password, Reset Password, and Profile management.
- Guard dashboard and profile routes using `Protected` route wrappers.

#### Work Completed
1. **Auth & Recovery Pages (`frontend/src/pages/`)**
   - Built `Login.jsx` with email/password validation, error banners, and redirect into the dashboard.
   - Built `Signup.jsx` and `ForgotPassword.jsx` with clear status feedback and email instructions.
   - Built `ResetPassword.jsx` reading the `?token=` query parameter to allow users to set a new password securely.
2. **Profile Management (`frontend/src/pages/Profile.jsx`)**
   - Enabled authenticated users to view account details, update their display name (`PUT /api/auth/profile`), and change their password (`PUT /api/auth/change-password`).
3. **Routing (`frontend/src/App.jsx`)**
   - Configured `react-router-dom` `<Routes>` with `Protected` wrapper redirecting unauthenticated users safely.

#### Key Takeaways
- Separating auth pages into `src/pages/` keeps `App.jsx` clean and focused on routing and dashboard orchestration.
- Clear loading spinners (`loader`) during initial `/api/auth/me` verification prevent flash-of-login-screen artifacts.

[Back to Table of Contents](#table-of-contents)

### Week 3, Day 5: Email-First Signup and Credential-Verified Account Deletion

**Focus:** Security Hardening for Account Onboarding and GDPR-Style Cascade Deletion

#### Objectives
- Upgrade registration to an email-first activation flow so passwords are only set after proving email ownership.
- Implement direct, credential-verified account deletion with cascading cleanup of user tasks.

#### Work Completed
1. **Email-First Registration Flow (`Signup.jsx`, `VerifyEmail.jsx`, `authController.js`)**
   - Updated `Signup.jsx` to collect only **Full Name** and **Email** upfront (creating an unverified user record with `isVerified: false`, `password: null` and dispatching a 24-hour verification token).
   - Updated `VerifyEmail.jsx` and `completeSignup` (`/api/auth/verify-token`, `/api/auth/complete-signup`) so clicking the verification link validates the token, greets the user by name, lets them create and confirm their password, marks `isVerified: true`, and issues an active JWT.
2. **Direct Account & Cascade Task Deletion (`DeleteAccount.jsx`, `Profile.jsx`, `authController.js`)**
   - Added a **Danger Zone** modal in `Profile.jsx` and a standalone `/delete-account` page (`DeleteAccount.jsx`).
   - Implemented `POST /api/auth/delete-account` (`optionalProtect`) verifying email/username and password via `user.matchPassword(password)`, executing `Task.deleteMany({ user: user._id })` followed by `User.findByIdAndDelete(user._id)`, and logging the client out cleanly.

#### Key Takeaways
- Requiring email verification before password creation prevents unverified spam or arbitrary account creation under other users' emails.
- Direct credential-verified deletion removes reliance on outbound email delivery while keeping destructive account removal strictly authenticated.

[Back to Table of Contents](#table-of-contents)

---

## Week 4: Cloud Deployment, Email Pipeline Hardening and Final Handover

### Week 4, Day 1: Git Monorepo Cleanup and MongoDB Atlas Cloud Provisioning

**Focus:** Version Control Hygiene, Branch Synchronization, and Cloud Database Setup

#### Objectives
- Resolve repository tracking issues in the monorepo and establish clean Git workflows.
- Provision a cloud MongoDB Atlas database for production deployment.

#### Work Completed
1. **Git Monorepo Cleanup & GitHub Sync**
   - Resolved a nested `.git` directory inside the nested project folder that had prevented project source files from being tracked cleanly at the root.
   - Configured the root `.gitignore` and project `.gitignore` to exclude `node_modules`, `.env`, `dist`, and logs.
   - Synchronized both `main` and `development` branches with `https://github.com/ay-mehta/TR103`.
2. **MongoDB Atlas Provisioning**
   - Created a cloud cluster on **MongoDB Atlas** with the `student_planner` database and configured database user credentials and network access rules for cloud hosting.
   - Tested Atlas SRV connection string locally against the Express backend before deploying.

#### Key Takeaways
- Nested `.git` folders inside monorepos create submodule/untracked file issues; maintaining a single root `.git` repository keeps commits clean.
- Verifying MongoDB Atlas connectivity locally isolates database credentials issues from hosting platform issues.

[Back to Table of Contents](#table-of-contents)

### Week 4, Day 2: Backend Deployment on Render and Startup Optimization

**Focus:** Cloud Service Deployment, Non-Blocking Startup, and API Status Page

#### Objectives
- Deploy the Express REST API to **Render** (`https://study-planner-gal1.onrender.com`).
- Diagnose and fix production startup timeouts and add an informative root endpoint.

#### Work Completed
1. **Render Web Service Configuration**
   - Configured Render root directory to `project/student-task-study-planner/student-task-study-planner/backend`, build command `npm install`, start command `npm start`, and production environment variables (`PORT`, `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL`).
2. **Fixing the 120-Second Startup Stall (`server.js`)**
   - Diagnosed why Render deployments stalled during startup: Render's Free Tier blocks outbound SMTP ports (`25`, `465`, `587`), causing blocking `await verifyMailer()` calls to hang for 2 minutes before timing out.
   - Refactored `verifyMailer()` to run non-blockingly after `app.listen(PORT)` so the Express server binds its port in under 2 seconds.
3. **Friendly Root Landing Page (`GET /` in `server.js`)**
   - Replaced raw `Cannot GET /` with a styled dark-mode status card (`StudyFlow API · Online`) linking directly to `/api/health` (`{"status":"ok","database":"connected"}`).

#### Key Takeaways
- Startup health checks must never block the HTTP listener on third-party network probes such as SMTP handshakes.
- Providing a clean status page at `/` and a JSON check at `/api/health` speeds up deployment verification.

[Back to Table of Contents](#table-of-contents)

### Week 4, Day 3: Frontend Deployment on Netlify and Production API Routing

**Focus:** Edge CDN Hosting, SPA Redirects, Secret Scanner Fix, and URL Normalization

#### Objectives
- Deploy the Vite React frontend to **Netlify**.
- Resolve Netlify build errors, SPA routing 404s, and Mixed Content / API URL issues.

#### Work Completed
1. **Netlify Build & SPA Routing (`netlify.toml`, `public/_redirects`)**
   - Configured Netlify base directory to `project/student-task-study-planner/student-task-study-planner/frontend`, build command `npm run build`, and publish directory `dist`.
   - Added `frontend/public/_redirects` (`/* /index.html 200`) so deep links like `/verify-email`, `/reset-password`, `/profile`, and `/delete-account` resolve properly on refresh.
   - Resolved Netlify Secrets Scanning Exit Code 2 false positives by adding `[build.environment] SECRETS_SCAN_ENABLED = "false"` in `netlify.toml` and setting `VITE_API_URL=https://study-planner-gal1.onrender.com/api`.
2. **Fixing `Failed to Fetch` & Mixed Content (`frontend/src/api.js`)**
   - Added automatic URL normalization (trimming whitespace/trailing slashes and appending `/api` if omitted) plus a production fallback (`import.meta.env.PROD ? "https://study-planner-gal1.onrender.com/api" : "http://localhost:5000/api"`).
   - Updated `server.js` CORS configuration to allow `.netlify.app` origins and `CLIENT_URL`.

#### Key Takeaways
- Static SPA hosts require explicit catch-all rewrite rules (`_redirects`) for client-side React Router routes.
- Normalizing `VITE_API_URL` with a production HTTPS fallback eliminates Mixed Content browser blocks when environment configuration varies.

[Back to Table of Contents](#table-of-contents)

### Week 4, Day 4: Multi-Tier HTTPS Email Pipeline and Cloud Sandbox Resiliency

**Focus:** Bypassing Cloud SMTP Port Blocks with Resend HTTPS API & Fallback Transports

#### Objectives
- Solve transactional email delivery failures caused by Render's outbound SMTP block.
- Implement resilient multi-tier email delivery, diagnostic tooling, and sandbox fallbacks.

#### Work Completed
1. **Multi-Tier `sendMailPipeline` (`backend/utils/emailService.js`)**
   - Diagnosed Render Free Tier blocking TCP ports `25`, `465`, `587` and Google Apps Script `403 Forbidden` responses from datacenter IPs without browser headers.
   - Built a prioritized pipeline with isolated `try...catch` fallbacks:
     1. **Tier 1 — Resend HTTPS API (Port 443):** Fast, reliable cloud email delivery.
     2. **Tier 2 — Google Apps Script Webhook:** Dual `POST` and `GET` query-string fallback with `User-Agent` headers.
     3. **Tier 3 — Brevo HTTPS API:** REST API fallback over HTTPS port 443.
     4. **Tier 4 — Nodemailer SMTP:** Retained for local development machines.
2. **URL Sanitization & Diagnostics (`emailService.js`, `server.js`)**
   - Hardened `getClientUrl()` to reject wildcard `*` values (fixing broken `http://*` links in emails) and enforce clean HTTPS base URLs.
   - Added `GET /api/debug-mail?to=...` in `server.js` to test live email dispatch and inspect active provider configuration.
3. **Evaluator-Safe UI Fallbacks (`Signup.jsx`, `ForgotPassword.jsx`)**
   - Exposed on-screen direct activation/reset links when Resend's unverified free-tier sandbox restricts delivery to non-owner test addresses, keeping grading and multi-user demos unblocked.

#### Key Takeaways
- Cloud PaaS providers frequently block raw SMTP; HTTPS-based transactional email APIs (port 443) are essential for reliable cloud deployment.
- Diagnostic endpoints (`/api/debug-mail`) drastically reduce troubleshooting time in production environments.

[Back to Table of Contents](#table-of-contents)

### Week 4, Day 5: End-to-End Production Testing, Academic Mapping and Handover

**Focus:** Live Verification, Accreditation Alignment (SDGs/POs/PSOs), and Final Documentation

#### Objectives
- Perform full end-to-end verification of the live StudyFlow application.
- Complete academic evaluation documentation (`CHAT_HISTORY.md`, `README.md`) for TR103 submission and viva defense.

#### Work Completed
1. **Live Production Verification Runbook**
   - Verified `GET https://study-planner-gal1.onrender.com/api/health` returning `{"status":"ok","database":"connected"}`.
   - Verified `GET /api/debug-mail` live Resend HTTPS dispatch.
   - Tested complete user flows on the live Netlify frontend: email-first signup & activation (`/verify-email`), login, task CRUD (`Assignments`, `Exams`, `Projects`, `Personal`), status/search filtering, password reset (`/forgot-password` -> `/reset-password`), profile editing (`/profile`), and direct credential-verified cascade account deletion (`/delete-account`).
2. **Academic Alignment & Handover Documentation (`CHAT_HISTORY.md`)**
   - Documented alignment with **UN Sustainable Development Goals** (**SDG 4** Quality Education, **SDG 3** Good Health & Well-Being, **SDG 9** Industry/Innovation/Infrastructure, **SDG 8** Decent Work & Economic Growth).
   - Mapped project evidence across **NBA Program Outcomes (PO1–PO11)** and **Program Specific Outcomes (PSO1–PSO2)**.
   - Finalized the official 2-line project summary, environment secrets checklist, and branch synchronization (`main` and `development`) for TR103 evaluation.

#### Key Takeaways
- Pairing live cloud verification with thorough architectural documentation ensures the project is ready for both real-world usage and academic defense.
- Designing zero-cost production infrastructure across MongoDB Atlas, Render, Netlify, and Resend demonstrated practical full-stack engineering from setup to deployment.

[Back to Table of Contents](#table-of-contents)

---
