# EduTask

A full-stack assignment management system with separate areas for students, lecturers and administrators. Built as a full-stack final project.

## Features
- JWT authentication with bcrypt-hashed passwords, and role-based areas (student / lecturer / admin)
- Management of users, student groups, assignments and submissions
- File submission, grading and lecturer comments
- Reports for administrators

## Tech stack
React 19, React Router, Vite · Node.js, Express 5, Multer · MySQL · JWT

## Running locally
1. Run `server/database/schema.sql`, then `server/database/seed.sql`, in MySQL. **The schema script drops and recreates the `assignment_system` database.**
2. Create `server/.env` with `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME=assignment_system`, `DB_PORT`, `PORT` and `JWT_SECRET`.
3. `cd server && npm install && node server.js`
4. `cd client && npm install && npm run dev`

Demo logins (all from `seed.sql`, passwords stored as bcrypt hashes): admin `admin@college.com` / `admin123`; lecturers and students use `pass123` with the emails listed in `seed.sql`.

Uploaded files are not included, so file links in the seed data do not resolve.

## My contribution
Among the areas I worked on: the users, submissions, assignments and groups server code, admin management pages, login, student assignment details, routing and database seed data. See the commit history for the full breakdown.

## Team
Built together with [TziporaBekerman](https://github.com/TziporaBekerman) and [batziyon](https://github.com/batziyon).
Original repository: [TziporaBekerman/EduTask](https://github.com/TziporaBekerman/EduTask).
In this copy, secrets and uploaded files were removed from the history.
