# Week 4 — Day 4: Multi-Tier HTTPS Email Pipeline & Cloud Sandbox Resiliency

**Focus:** Bypassing Cloud SMTP Port Blocks with Resend HTTPS API & Fallback Transports

## Objectives
- Solve transactional email delivery failures caused by Render's outbound SMTP block.
- Implement resilient multi-tier email delivery, diagnostic tooling, and sandbox fallbacks.

## Work Completed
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

## Key Takeaways
- Cloud PaaS providers frequently block raw SMTP; HTTPS-based transactional email APIs (port 443) are essential for reliable cloud deployment.
- Diagnostic endpoints (`/api/debug-mail`) drastically reduce troubleshooting time in production environments.
