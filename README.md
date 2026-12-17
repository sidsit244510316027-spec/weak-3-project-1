# Task Manager

A full-stack task manager. Each user registers, logs in and manages a private task list.

## Features
- Registration and login with JWT (2-hour sessions)
- Create, view, edit and delete tasks
- Status (to do, in progress, done), due date and status filter
- Passwords hashed with bcrypt; rate limiting on auth routes

## Tech stack
| Layer | Tools |
|---|---|
| Frontend | React 18, Vite |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Auth | jsonwebtoken, bcryptjs |

## Project structure
    task-manager/
      server/
        index.js      app setup and error handling
        auth.js       register, login, JWT middleware
        tasks.js      task CRUD routes
        models.js     User and Task schemas
        .env.example  environment variables
      client/
        src/
          main.jsx    app root and session state
          Auth.jsx    login and registration
          Tasks.jsx   task list and form
          api.js      fetch wrapper that sends the token
          styles.css

## Getting started
You need Node.js 20.6 or newer and MongoDB (local or Atlas).

### 1. Backend
    cd server
    cp .env.example .env
    npm install
    npm run dev

Set these in `server/.env` before starting:

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Random string of at least 32 characters |
| `PORT` | API port, default 4000 |

### 2. Frontend
In a second terminal:

    cd client
    npm install
    npm run dev

Open http://localhost:5173. Vite forwards `/api` requests to port 4000. If you change `PORT`, update `client/vite.config.js` too.

## API
Send and receive JSON. Task routes need the header `Authorization: Bearer <token>`.

| Method | Path | Body | Success |
|---|---|---|---|
| POST | `/api/auth/register` | `email`, `password` (8 to 72 characters) | 201, token |
| POST | `/api/auth/login` | `email`, `password` | 200, token |
| GET | `/api/tasks` | none | 200, list |
| GET | `/api/tasks/:id` | none | 200, task |
| POST | `/api/tasks` | `title`, optional `description`, `status`, `dueDate` | 201, task |
| PATCH | `/api/tasks/:id` | any task fields | 200, task |
| DELETE | `/api/tasks/:id` | none | 204 |

`status` is `todo`, `doing` or `done`. `dueDate` uses `YYYY-MM-DD`.

Errors look like `{ "error": "message" }`, with status 400, 401, 404, 409, 429 or 500.

## Troubleshooting
- **"Set MONGO_URI and a JWT_SECRET"**: check that `server/.env` exists and both values are set.
- **Connection refused from MongoDB**: start your local MongoDB, or check the Atlas connection string and IP access list.
- **"Cannot reach the server"**: make sure the backend is running.

## Limitations
- The token is stored in localStorage, which is exposed if the site has an XSS flaw.
- No refresh tokens, password reset or automated tests.
- Not set up for production: Express does not serve the built frontend yet. Use HTTPS when you deploy.
