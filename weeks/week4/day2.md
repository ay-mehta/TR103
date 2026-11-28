# Week 4 — Day 2: Backend Deployment on Render & Startup Optimization

**Focus:** Cloud Service Deployment, Non-Blocking Startup, and API Status Page

## Objectives
- Deploy the Express REST API to **Render** (`https://study-planner-gal1.onrender.com`).
- Diagnose and fix production startup timeouts and add an informative root endpoint.

## Work Completed
1. **Render Web Service Configuration**
   - Configured Render root directory to `project/student-task-study-planner/student-task-study-planner/backend`, build command `npm install`, start command `npm start`, and production environment variables (`PORT`, `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL`).
2. **Fixing the 120-Second Startup Stall (`server.js`)**
   - Diagnosed why Render deployments stalled during startup: Render's Free Tier blocks outbound SMTP ports (`25`, `465`, `587`), causing blocking `await verifyMailer()` calls to hang for 2 minutes before timing out.
   - Refactored `verifyMailer()` to run non-blockingly after `app.listen(PORT)` so the Express server binds its port in under 2 seconds.
3. **Friendly Root Landing Page (`GET /` in `server.js`)**
   - Replaced raw `Cannot GET /` with a styled dark-mode status card (`StudyFlow API · Online`) linking directly to `/api/health` (`{"status":"ok","database":"connected"}`).

## Key Takeaways
- Startup health checks must never block the HTTP listener on third-party network probes such as SMTP handshakes.
- Providing a clean status page at `/` and a JSON check at `/api/health` speeds up deployment verification.
