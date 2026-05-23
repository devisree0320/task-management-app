# TaskFlow — Task Management App
### By Devisree | Thiranex Internship Task 2

---

## 📁 Folder Structure
```
taskapp/
├── backend/
│   ├── server.js          ← main server file
│   ├── .env               ← secret config
│   ├── package.json       ← dependencies
│   ├── models/
│   │   ├── User.js        ← user database model
│   │   └── Task.js        ← task database model
│   ├── routes/
│   │   ├── auth.js        ← login & register APIs
│   │   └── tasks.js       ← CRUD task APIs
│   └── middleware/
│       └── auth.js        ← JWT token checker
└── frontend/
    └── index.html         ← complete UI
```

---

## 🚀 HOW TO RUN (Step by Step)

### Step 1 — Install Node.js
Download from: https://nodejs.org (LTS version)

### Step 2 — Install MongoDB
Download from: https://www.mongodb.com/try/download/community
OR use MongoDB Atlas (free cloud DB): https://cloud.mongodb.com

### Step 3 — Setup Backend
Open terminal in the `backend` folder:
```bash
npm install
```
Then start the server:
```bash
npm run dev
```
You should see: ✅ MongoDB connected + 🚀 Server running on http://localhost:5000

### Step 4 — Open Frontend
Just open `frontend/index.html` in your browser.
That's it! Register an account and start adding tasks.

---

## ✅ Features
- User Register & Login (JWT auth)
- Add tasks with title, description, priority
- Kanban board: To Do → In Progress → Done
- Edit any task
- Delete tasks
- Stats dashboard
- Fully responsive (mobile + desktop)
