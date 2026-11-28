# Week 2 — Day 2: Mongoose Models for Users & Tasks

**Focus:** Schema Validation, Password Hashing Hooks, and Secure Token Generation

## Objectives
- Implement `User.js` and `Task.js` Mongoose models with strict validation and security helpers.

## Work Completed
1. **User Model (`backend/models/User.js`)**
   - Defined fields for `name`, `email` (unique, trimmed, lowercase, email regex validation), and `password` (`default: null` to support verification-first signup).
   - Added token and expiry fields for email verification (`verificationToken`, `verificationTokenExpiry`), password reset (`resetPasswordToken`, `resetPasswordTokenExpiry`), and account deletion.
   - Added a Mongoose `pre("save")` hook using `bcryptjs` (salt rounds: `12`) to automatically hash modified passwords before saving.
   - Added instance methods `matchPassword(enteredPassword)` and `generateToken()` (`crypto.randomBytes(32).toString("hex")`).
2. **Task Model (`backend/models/Task.js`)**
   - Defined `user` (`ObjectId`, `ref: "User"`, required) to bind every task to its owner.
   - Added `title` (required, max 100 chars), `description` (max 1000 chars), `category` (`enum: ["Assignments", "Exams", "Projects", "Personal"]`, default `"Assignments"`), `deadline` (`Date`), and `completed` (`Boolean`, default `false`) with `{ timestamps: true }`.

## Key Takeaways
- Encapsulating password hashing and comparison on the `User` model keeps security logic out of controllers and prevents plaintext password persistence.
- Using `crypto.randomBytes(32)` provides high-entropy single-use tokens for verification and reset flows.
