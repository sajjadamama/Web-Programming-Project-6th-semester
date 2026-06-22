# Task Management System (MERN)

A full-stack task management application built with **MongoDB, Express, React, and Node.js**. Tasks are organized in a three-column Kanban board (To Do → In Progress → Done) with support for priorities, deadlines, and assignees.

---

## Features

- **Kanban board** — three columns: To Do, In Progress, Done
- **Create tasks** with title, description, priority, deadline, and assignee
- **Edit tasks** inline directly on the board card
- **Delete tasks** with a single click
- **Move tasks** between columns using quick-action buttons
- **Live task metrics** in the header (total, in-progress, done counts)
- **Health check endpoint** (`GET /api/health`) for monitoring
- **Seed script** to populate the database with sample data

---

## Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Frontend  | React 18, Vite 7                  |
| Backend   | Node.js, Express 4                |
| Database  | MongoDB (via Mongoose 8)          |
| Dev tools | Nodemon, Concurrently             |

---

## Project Structure

```
task-management-system/
├── package.json            # Root — runs both client & server together
├── client/                 # React + Vite frontend
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── main.jsx
│       ├── App.jsx         # Main app component (all UI logic)
│       ├── App.css
│       └── style.css
└── server/                 # Express + MongoDB backend
    ├── .env.example
    └── src/
        ├── index.js            # App entry point
        ├── config/
        │   └── db.js           # MongoDB connection
        ├── models/
        │   └── Task.js         # Mongoose schema
        ├── controllers/
        │   └── tasksController.js
        ├── routes/
        │   └── tasks.js
        └── seed.js             # Sample data seeder
```

---

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **MongoDB** running locally (`mongodb://127.0.0.1:27017`) **or** a MongoDB Atlas URI

### 1. Install dependencies

```bash
# From the project root
npm install

# Install client and server dependencies
npm run install:all
```

### 2. Configure environment

```bash
cp server/.env.example server/.env
```

Open `server/.env` and update the values:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/task_manager
```

For MongoDB Atlas, replace `MONGODB_URI` with your connection string.

### 3. (Optional) Seed sample data

```bash
npm --prefix server run seed
```

### 4. Run the app

```bash
npm run dev
```

This starts both servers concurrently:

| Service  | URL                       |
|----------|---------------------------|
| Frontend | http://localhost:5173     |
| Backend  | http://localhost:5000     |

To run them separately:

```bash
npm run client   # frontend only
npm run server   # backend only
```

---

## API Reference

Base URL: `http://localhost:5000/api`

### Tasks

| Method | Endpoint        | Description          |
|--------|-----------------|----------------------|
| GET    | `/tasks`        | Get all tasks        |
| POST   | `/tasks`        | Create a new task    |
| GET    | `/tasks/:id`    | Get a task by ID     |
| PUT    | `/tasks/:id`    | Update a task        |
| DELETE | `/tasks/:id`    | Delete a task        |

### Health Check

| Method | Endpoint   | Description          |
|--------|------------|----------------------|
| GET    | `/health`  | Returns `{ status: "ok" }` |

### Task Schema

```json
{
  "title":       "string (required, max 120 chars)",
  "description": "string (optional, max 1000 chars)",
  "status":      "todo | in-progress | done",
  "priority":    "low | medium | high",
  "deadline":    "ISO date string or null",
  "assignee":    "string (optional, max 80 chars)"
}
```

### Example Request

```bash
# Create a task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Set up CI pipeline",
    "priority": "high",
    "assignee": "Amama",
    "deadline": "2026-06-30"
  }'
```

---

## Available Scripts

| Location | Command                  | Description                              |
|----------|--------------------------|------------------------------------------|
| Root     | `npm run dev`            | Start both client and server             |
| Root     | `npm run client`         | Start frontend only                      |
| Root     | `npm run server`         | Start backend only                       |
| Root     | `npm run install:all`    | Install all client + server dependencies |
| Server   | `npm run seed`           | Seed the database with sample tasks      |
| Server   | `npm start`              | Run server in production mode            |
| Client   | `npm run build`          | Build frontend for production            |
| Client   | `npm run preview`        | Preview the production build             |

---

## Environment Variables

| Variable      | Default                                       | Description              |
|---------------|-----------------------------------------------|--------------------------|
| `PORT`        | `5000`                                        | Backend server port      |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/task_manager`      | MongoDB connection string |

---

## Authors

Built as a Web Development final project — FAST NUCES, Chiniot-Faisalabad Campus.
