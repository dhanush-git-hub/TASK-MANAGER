# TaskFlow – Full-Stack Task Management Web Application

TaskFlow is a modern, responsive, SaaS-grade Task Management web application built with React, Vite, Tailwind CSS, Node.js, Express, and MongoDB.

---

## 🚀 Features

### 1. User Authentication & Security
- User registration, login, and session persistence via `localStorage`.
- Secure password hashing with `bcryptjs`.
- Stateless JWT authentication with Bearer token authorization headers.
- Route guards (`ProtectedRoute` & `PublicRoute`) in React Router.
- Password hashes and sensitive fields strictly excluded from JSON responses.
- Strict cross-user isolation (users can only view, edit, and delete their own tasks).

### 2. Comprehensive Dashboard
- **Total Tasks**: Total count of all user tasks.
- **In Progress**: Active tasks currently underway.
- **Completed**: Successfully finished tasks.
- **Overdue**: Tasks past their due date that remain incomplete (highlighted in red).
- **Completion Rate**: Live visual percentage bar calculating `(completed / total) * 100`.
- **Recently Created Tasks**: Quick list of newly created tasks.
- **Upcoming Deadlines**: Earliest pending deadlines for timely prioritization.

### 3. Task Management (CRUD)
- **Create**: Add new tasks with title, description, priority (`Low`, `Medium`, `High`), status (`Pending`, `In Progress`, `Completed`), and due date.
- **Read & Search**: Instant debounced search by title.
- **Filter**: Filter by Status (`All`, `Pending`, `In Progress`, `Completed`) and Priority (`All`, `Low`, `Medium`, `High`).
- **Sort**: Sort by Creation Date (Newest/Oldest) or Due Date (Earliest/Latest).
- **Update**: Edit full task details inside a modal dialog.
- **Status Toggle**: Fast one-click completion toggle on card icons with optimistic UI updates.
- **Delete**: Safe task deletion with confirmation and loader feedback.

### 4. Profile & Account Settings
- Display user details, email address, and joined date.
- Update user display name with instant state sync.
- Secure password change form with current password verification and length validation.

---

## 🛠️ Technology Stack

- **Frontend**: React 19, Vite, Tailwind CSS v4, React Router v7, Axios, Lucide React icons.
- **Backend**: Node.js, Express.js, Mongoose, JSON Web Token (JWT), bcryptjs, CORS, Dotenv.
- **Database**: MongoDB (Local or MongoDB Atlas free M0 tier).

---

## 📂 Project Structure

```text
Task_manager/
├── backend/
│   ├── config/
│   │   └── db.js               # MongoDB Mongoose connection
│   ├── controllers/
│   │   ├── authController.js   # Register, Login, Me, Profile, Password
│   │   └── taskController.js   # Task CRUD, filters, metrics summary
│   ├── middleware/
│   │   ├── authMiddleware.js   # JWT verification & req.user attachment
│   │   └── errorMiddleware.js  # Centralized error handler
│   ├── models/
│   │   ├── User.js             # User Mongoose schema
│   │   └── Task.js             # Task Mongoose schema
│   ├── routes/
│   │   ├── authRoutes.js       # Auth endpoints
│   │   └── taskRoutes.js       # Task endpoints
│   ├── test-suite.js           # Integration & authorization test suite
│   ├── server.js               # Express application entrypoint
│   ├── .env.example            # Backend environment template
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AppLayout.jsx       # Responsive desktop sidebar & mobile drawer
│   │   │   ├── ProtectedRoute.jsx  # Auth guard wrapper
│   │   │   └── TaskModal.jsx       # Task create & edit modal dialog
│   │   ├── context/
│   │   │   └── AuthContext.jsx     # User authentication state provider
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx       # Metric cards, completion rate, recent tasks
│   │   │   ├── Tasks.jsx           # Task cards, search, filters, sort, CRUD
│   │   │   ├── Profile.jsx         # Profile settings & change password
│   │   │   ├── Login.jsx           # Sign in page
│   │   │   └── Register.jsx        # Account registration page
│   │   ├── services/
│   │   │   └── api.js              # Axios instance with JWT interceptors
│   │   ├── App.jsx                 # Route definitions
│   │   ├── main.jsx                # React root mount
│   │   └── index.css               # Tailwind CSS entrypoint
│   ├── .env.example                # Frontend environment template
│   ├── vite.config.js              # Vite configuration
│   └── package.json
│
├── PROJECT_PROGRESS.md             # Development phase checklist
└── README.md
```

---

## ⚙️ Environment Variables

### Backend (`backend/.env`)

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your_jwt_secret_key_here
CLIENT_URL=http://localhost:5173
```

> **For MongoDB Atlas (Free Tier)**:
> Replace `MONGODB_URI` with your connection string:
> `mongodb+srv://<username>:<password>@cluster0.mongodb.net/taskflow?retryWrites=true&w=majority`

### Frontend (`frontend/.env`)

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

---

## 🏃 Getting Started Locally

### Prerequisites
- Node.js (v18 or newer)
- npm or pnpm
- Local MongoDB or MongoDB Atlas account

### 1. Backend Setup
```bash
cd backend
npm install
# Copy environment file
cp .env.example .env
# Start development server
npm run dev
```
Backend API will be running on `http://localhost:5000`.

### 2. Frontend Setup
In a new terminal window:
```bash
cd frontend
npm install
# Copy environment file
cp .env.example .env
# Start frontend development server
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

---

## 📡 REST API Reference

### Authentication & Profile (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register new user account |
| `POST` | `/api/auth/login` | Public | Log in user and receive JWT token |
| `GET` | `/api/auth/me` | Private | Get current authenticated user details |
| `PUT` | `/api/auth/profile` | Private | Update user display name |
| `PUT` | `/api/auth/change-password` | Private | Verify current password and set new password |

### Tasks (`/api/tasks`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/tasks/stats/summary` | Private | Get dashboard metrics (total, in progress, completed, overdue, etc.) |
| `GET` | `/api/tasks` | Private | Get tasks with query params (`search`, `status`, `priority`, `sortBy`, `order`) |
| `POST` | `/api/tasks` | Private | Create new task |
| `GET` | `/api/tasks/:id` | Private | Get single task by ID (with ownership check) |
| `PUT` | `/api/tasks/:id` | Private | Update task by ID (with ownership check) |
| `DELETE` | `/api/tasks/:id` | Private | Delete task by ID (with ownership check) |

---

## 🧪 Testing

Run backend automated integration test suite:
```bash
node backend/test-suite.js
```

Verify frontend production build:
```bash
npm run build --prefix frontend
```

---

## 🌐 100% Free Tier Deployment Guide

### 1. Database: MongoDB Atlas (Free M0 Tier)
1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas) and sign up for a free account.
2. Create a free **M0 Sandbox** cluster.
3. In **Database Access**, create a user with username and password.
4. In **Network Access**, add IP `0.0.0.0/0` (Allow access from anywhere).
5. Click **Connect** -> **Drivers** -> copy your connection URI string.

### 2. Backend: Render (Free Tier)
1. Push your repository to GitHub.
2. Sign up on [render.com](https://render.com).
3. Click **New +** -> **Web Service** -> connect your repository.
4. Set:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
5. Under **Environment Variables**, add:
   - `PORT`: `5000`
   - `MONGODB_URI`: `<Your MongoDB Atlas Connection String>`
   - `JWT_SECRET`: `<A random secret string>`
   - `CLIENT_URL`: `<Your Vercel frontend URL>`
6. Deploy service. Copy your backend service URL (e.g., `https://taskflow-api.onrender.com`).

### 3. Frontend: Vercel (Free Tier)
1. Go to [vercel.com](https://vercel.com) and connect your GitHub repository.
2. Set:
   - **Framework Preset**: `Vite`
   - **Root Directory**: `frontend`
3. Under **Environment Variables**, add:
   - `VITE_API_BASE_URL`: `https://taskflow-api.onrender.com/api`
4. Click **Deploy**. Your application is live!

---

## 📄 License
MIT License. Built for modern productivity.
