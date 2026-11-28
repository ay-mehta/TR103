# Week 4 — Day 3: Frontend Deployment on Netlify & Production API Routing

**Focus:** Edge CDN Hosting, SPA Redirects, Secret Scanner Fix, and URL Normalization

## Objectives
- Deploy the Vite React frontend to **Netlify**.
- Resolve Netlify build errors, SPA routing 404s, and Mixed Content / API URL issues.

## Work Completed
1. **Netlify Build & SPA Routing (`netlify.toml`, `public/_redirects`)**
   - Configured Netlify base directory to `project/student-task-study-planner/student-task-study-planner/frontend`, build command `npm run build`, and publish directory `dist`.
   - Added `frontend/public/_redirects` (`/* /index.html 200`) so deep links like `/verify-email`, `/reset-password`, `/profile`, and `/delete-account` resolve properly on refresh.
   - Resolved Netlify Secrets Scanning Exit Code 2 false positives by adding `[build.environment] SECRETS_SCAN_ENABLED = "false"` in `netlify.toml` and setting `VITE_API_URL=https://study-planner-gal1.onrender.com/api`.
2. **Fixing `Failed to Fetch` & Mixed Content (`frontend/src/api.js`)**
   - Added automatic URL normalization (trimming whitespace/trailing slashes and appending `/api` if omitted) plus a production fallback (`import.meta.env.PROD ? "https://study-planner-gal1.onrender.com/api" : "http://localhost:5000/api"`).
   - Updated `server.js` CORS configuration to allow `.netlify.app` origins and `CLIENT_URL`.

## Key Takeaways
- Static SPA hosts require explicit catch-all rewrite rules (`_redirects`) for client-side React Router routes.
- Normalizing `VITE_API_URL` with a production HTTPS fallback eliminates Mixed Content browser blocks when environment configuration varies.
