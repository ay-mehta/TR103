# Week 2 — Day 1: Express.js Server Setup & MongoDB Connection

**Focus:** Backend Initialization, Database Connectivity, CORS, and Error Middleware

## Objectives
- Bootstrap the Express.js API server in `backend/`.
- Connect Mongoose to MongoDB and configure foundational middleware.

## Work Completed
1. **Backend Package & Environment Setup**
   - Initialized `backend/package.json` with `"type": "module"` and installed `express`, `mongoose`, `dotenv`, `cors`, `bcryptjs`, `jsonwebtoken`, `nodemailer`, and `nodemon`.
   - Configured `backend/.env.example` (`PORT`, `MONGODB_URI`, `CLIENT_URL`, `JWT_SECRET`) and loaded environment variables at startup with `import "dotenv/config"`.
2. **Database & Middleware (`config/db.js`, `middleware/errorHandler.js`)**
   - Implemented `connectDB()` in `backend/config/db.js` using `mongoose.connect(process.env.MONGODB_URI)` with clean connection logging.
   - Created `backend/middleware/errorHandler.js` to handle Mongoose validation errors, cast errors, and unexpected server exceptions with consistent JSON error responses.
3. **Server Entry Point (`server.js`)**
   - Configured `express.json()` body parsing, CORS origin handling for `localhost` and production origins, and the `GET /api/health` endpoint returning `{ status: "ok", database: "connected" }`.

## Key Takeaways
- Importing `dotenv/config` as the very first line in `server.js` avoids ES module import hoisting issues where environment variables are undefined in imported modules.
- A centralized error handler keeps controller logic concise and responses uniform.
