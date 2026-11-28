# Week 4 — Day 1: Git Monorepo Cleanup & MongoDB Atlas Cloud Provisioning

**Focus:** Version Control Hygiene, Branch Synchronization, and Cloud Database Setup

## Objectives
- Resolve repository tracking issues in the monorepo and establish clean Git workflows.
- Provision a cloud MongoDB Atlas database for production deployment.

## Work Completed
1. **Git Monorepo Cleanup & GitHub Sync**
   - Resolved a nested `.git` directory inside the nested project folder that had prevented project source files from being tracked cleanly at the root.
   - Configured the root `.gitignore` and project `.gitignore` to exclude `node_modules`, `.env`, `dist`, and logs.
   - Synchronized both `main` and `development` branches with `https://github.com/ay-mehta/TR103`.
2. **MongoDB Atlas Provisioning**
   - Created a cloud cluster on **MongoDB Atlas** with the `student_planner` database and configured database user credentials and network access rules for cloud hosting.
   - Tested Atlas SRV connection string locally against the Express backend before deploying.

## Key Takeaways
- Nested `.git` folders inside monorepos create submodule/untracked file issues; maintaining a single root `.git` repository keeps commits clean.
- Verifying MongoDB Atlas connectivity locally isolates database credentials issues from hosting platform issues.
