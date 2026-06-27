# TodoFlow

A full-stack Todo application built with **React** (frontend) and **Node.js + Express** (backend). Todos are saved to a local JSON file — no database setup required.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works — Application Flow](#how-it-works--application-flow)
- [Features](#features)
  - [Todo List Page](#todo-list-page-)
  - [Todo Detail Page](#todo-detail-page-)
- [API Overview](#api-overview)
- [Getting Started](#getting-started)
- [Troubleshooting](#troubleshooting)

---

## Tech Stack

| Layer    | Technology                                      |
|----------|-------------------------------------------------|
| Frontend | React 18, plain CSS, History API routing        |
| Backend  | Node.js, Express 4                              |
| Storage  | JSON flat-file — `backend/data/todos.json`      |

---

## Project Structure

```
todo-app/
├── backend/
│   ├── src/
│   │   ├── index.js          # Express server entry point
│   │   ├── store.js          # Reads/writes todos.json
│   │   └── routes/
│   │       └── todos.js      # All CRUD route handlers
│   ├── data/
│   │   └── todos.json        # Auto-created on first run
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── index.html        # HTML shell
│   ├── src/
│   │   ├── App.js            # Root component + client-side router
│   │   ├── App.css           # Global dark-theme styles
│   │   ├── api/
│   │   │   └── todos.js      # fetch() wrapper for all API calls
│   │   └── pages/
│   │       ├── TodoList.js   # Page 1 — todo list
│   │       └── TodoDetail.js # Page 2 — single todo detail
│   └── package.json
│
├── docs/
│   ├── API.md                # Full REST API reference
│   └── FEATURES.md           # Detailed feature documentation
│
└── README.md
```

---

## How It Works — Application Flow

```
Browser (React)
     │
     │  HTTP requests (fetch)
     ▼
Express API  ──────►  store.js  ──────►  todos.json
(port 3001)           (read/write)        (data file)
```

### Request lifecycle

1. **User action** (e.g. clicks "Add") triggers a function in a React page component.
2. The page calls a method in `src/api/todos.js` which fires a `fetch()` request to the Express backend.
3. Express receives the request in `src/routes/todos.js`, validates input, and calls `store.js`.
4. `store.js` reads `todos.json` from disk, applies the change (create / update / delete), and writes it back.
5. The updated todo (or confirmation) is returned as JSON.
6. React updates state and re-renders the UI — no full page reload.

### Client-side routing (no React Router)

The app has **two real pages**, implemented using the browser's native History API:

| URL | Component rendered |
|-----|--------------------|
| `/` | `TodoList.js` |
| `/todo?id=<uuid>` | `TodoDetail.js` |

`App.js` reads `window.location.pathname` and renders the matching page. Navigation (e.g. clicking a todo row or the back button) calls `window.history.pushState()` and dispatches a `popstate` event, which triggers a re-render.

---

## Features

### Todo List Page (`/`)

#### Adding a todo
- Type a title in the top input and press **Add** or hit Enter for a quick add.
- Click ▼ to expand the form and optionally fill in:
  - **Description** — extra context
  - **Priority** — High / Medium / Low
  - **Due date** — date picker
  - **Tags** — comma-separated labels (e.g. `work, urgent`)

#### Viewing todos
Each row shows:
- A **completion circle** (click to toggle)
- **Title** (struck through when done)
- **Priority badge** (colour-coded: red / yellow / green)
- **Due date indicator** — `Xd overdue`, `Due today`, `Due tomorrow`, or the date
- **Tag pills** — up to 3 shown inline
- **Subtask progress** — e.g. `☑ 2/4`

#### Filtering & sorting
- **Status tabs** — All / Active / Completed
- **Priority dropdown** — filter to High, Medium, or Low
- **Sort dropdown** — Newest, Oldest, Due date, Priority
- **Search bar** — full-text search across title and description (applied server-side)

All filters are combinable.

#### Stats bar
Shows live counts: total todos, completed, active, and overdue (overdue count appears in red).

#### Actions
- **✏️ Edit** — opens a modal to update any field without leaving the list
- **🗑️ Delete** — removes the todo after confirmation
- **Clear completed** — bulk-deletes all completed todos (button appears when any exist)

---

### Todo Detail Page (`/todo?id=<uuid>`)

Reached by clicking any todo row on the list, or by navigating directly with a `?id=` query parameter.

#### Header area
- Full title (struck through if completed)
- Live due-date status badge
- Buttons: **Complete / Reopen**, **Edit**, **Delete**

#### Metadata panel
A grid showing all fields at a glance:

| Field | Notes |
|-------|-------|
| Status | Active or Completed (with colour) |
| Priority | Styled badge |
| Due Date | Human-readable format |
| Created At | Date + time |
| Last Updated | Updates on every save |
| Completed At | Set automatically when marked done |

#### Description
Full description rendered with preserved line breaks.

#### Tags
All tags displayed as `#tag` pills.

#### Subtasks (checklist)
- Add sub-items to break the todo into steps.
- Check/uncheck individual subtasks.
- A **progress bar** shows percentage complete (e.g. 2/4 = 50%).
- Delete subtasks individually with ✕.
- Press Enter in the input or click **Add** to add a new one.

#### Notes
- Free-form text area for links, reminders, or extra context.
- Click **Save notes** — a `✓ Saved` confirmation appears.
- Notes are separate from the description and can be edited freely at any time.

#### Inline editing
Click **Edit** to switch the card to an edit form. Cancel returns to read-only without saving.

---

## API Overview

Full details in [`docs/API.md`](./docs/API.md).

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/todos` | List all todos (supports filtering & sorting) |
| `GET` | `/api/todos/:id` | Get a single todo by ID |
| `POST` | `/api/todos` | Create a new todo |
| `PUT` | `/api/todos/:id` | Full update (replace all fields) |
| `PATCH` | `/api/todos/:id` | Partial update (e.g. toggle complete, save notes) |
| `DELETE` | `/api/todos/:id` | Delete a single todo |
| `DELETE` | `/api/todos?clearCompleted=true` | Bulk-delete all completed todos |
| `GET` | `/health` | Health check |

Every todo is identified by a **UUID v4** generated at creation time and stored alongside these fields:

```
id, title, description, completed, priority, dueDate,
tags, notes, subtasks, createdAt, updatedAt, completedAt
```

---

## Getting Started

### Prerequisites
- **Node.js 16+** — download from [nodejs.org](https://nodejs.org) (choose LTS)
- After installing, close and reopen your terminal, then verify:
  ```
  node --version
  npm --version
  ```

### 1 — Start the backend

```bash
cd todo-app/backend
npm install
npm start
```

Expected output: `Todo API running on http://localhost:3001`

The file `backend/data/todos.json` is created automatically on first run.

### 2 — Start the frontend

Open a **second terminal**:

```bash
cd todo-app/frontend
npm install react@18 react-dom@18 react-scripts@5
npm start
```

The browser opens at `http://localhost:3000` automatically.

> Both servers must be running at the same time.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `npm is not recognized` | Node.js is not installed — see Prerequisites above |
| `Can't resolve 'react-dom/client'` | Run `npm install react@18 react-dom@18 react-scripts@5` in the frontend folder |
| `Port 3001 already in use` | Run `npx kill-port 3001` then restart the backend |
| Blank page / API errors in browser | Make sure the backend started without errors before using the app |
| Changes not saving | Check the backend terminal for error output |
