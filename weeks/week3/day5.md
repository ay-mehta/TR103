# Week 3 — Day 5: Email-First Signup & Credential-Verified Account Deletion

**Focus:** Security Hardening for Account Onboarding and GDPR-Style Cascade Deletion

## Objectives
- Upgrade registration to an email-first activation flow so passwords are only set after proving email ownership.
- Implement direct, credential-verified account deletion with cascading cleanup of user tasks.

## Work Completed
1. **Email-First Registration Flow (`Signup.jsx`, `VerifyEmail.jsx`, `authController.js`)**
   - Updated `Signup.jsx` to collect only **Full Name** and **Email** upfront (creating an unverified user record with `isVerified: false`, `password: null` and dispatching a 24-hour verification token).
   - Updated `VerifyEmail.jsx` and `completeSignup` (`/api/auth/verify-token`, `/api/auth/complete-signup`) so clicking the verification link validates the token, greets the user by name, lets them create and confirm their password, marks `isVerified: true`, and issues an active JWT.
2. **Direct Account & Cascade Task Deletion (`DeleteAccount.jsx`, `Profile.jsx`, `authController.js`)**
   - Added a **Danger Zone** modal in `Profile.jsx` and a standalone `/delete-account` page (`DeleteAccount.jsx`).
   - Implemented `POST /api/auth/delete-account` (`optionalProtect`) verifying email/username and password via `user.matchPassword(password)`, executing `Task.deleteMany({ user: user._id })` followed by `User.findByIdAndDelete(user._id)`, and logging the client out cleanly.

## Key Takeaways
- Requiring email verification before password creation prevents unverified spam or arbitrary account creation under other users' emails.
- Direct credential-verified deletion removes reliance on outbound email delivery while keeping destructive account removal strictly authenticated.
