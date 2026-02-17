# Scalable Web Application with Auth & Dashboard

A professional task management application built as part of a Frontend Developer Internship assignment. This project demonstrates clean code structure, secure authentication, and a responsive modern UI.

## 🚀 Project Overview

This is a Full-Stack (MERN) application that allows users to register, login, and manage their tasks efficiently. It features a secure JWT-based authentication system and a robust dashboard for CRUD operations on tasks.

## 🛠️ Tech Stack

- **Frontend**: React.js, Vite, TailwindCSS, Axios, React Router, Context API, Lucide Icons, Framer Motion.
- **Backend**: Node.js, Express, MongoDB, Mongoose, JWT, bcrypt.

## 📂 Project Structure

```text
/
├── server/                 # Backend Node.js/Express
│   ├── config/             # DB & other configs
│   ├── controllers/        # Request handlers
│   ├── middleware/         # Auth & error middleware
│   ├── models/             # Mongoose schemas
│   ├── routes/             # API route definitions
│   └── index.js            # Main entry point
└── client/                 # Frontend React/Vite
    ├── src/
    │   ├── components/     # Reusable UI components
    │   ├── context/        # Global state (Auth)
    │   ├── hooks/          # Custom react hooks
    │   ├── pages/          # Full page components
    │   ├── services/       # API interaction layer
    │   └── App.jsx         # Routing & main logic
    └── tailwind.config.js  # Styling configuration
```

## 🛣️ API Routes

### Authentication
- `POST /api/auth/register` - Create a new user.
- `POST /api/auth/login` - Authenticate user & get token.
- `GET /api/auth/me` - Get current user profile (Protected).

### Tasks (All Protected)
- `GET /api/tasks` - Fetch all tasks for the logged-in user (supports `search` and `status` filter).
- `POST /api/tasks` - Create a new task.
- `GET /api/tasks/:id` - Get details of a single task.
- `PUT /api/tasks/:id` - Update an existing task.
- `DELETE /api/tasks/:id` - Remove a task.

## 🔐 Authentication Flow

1. **Registration**: User submits name, email, and password. The backend hashes the password using `bcrypt` and stores it in MongoDB.
2. **Login**: User submits credentials. Backend verifies the password and generates a **JWT (JSON Web Token)**.
3. **Storage**: The token is sent to the client and stored in `localStorage`.
4. **Authorized Requests**: For every protected API call, the Frontend includes the token in the `Authorization: Bearer <token>` header.
5. **Verification**: The `authMiddleware` on the server decodes the token, verifies the user, and attaches the user object to the request.

## 📊 Database Schema Design

### User Model
- `name`: String (Required)
- `email`: String (Unique, Required)
- `password`: String (Hashed, Required)
- `createdAt`: Date

### Task Model
- `title`: String (Required)
- `description`: String (Required)
- `status`: String (Enum: pending, in-progress, completed)
- `user`: ObjectId (Reference to User)
- `createdAt`: Date

## 📈 How to Scale for Production

1. **Backend Optimizations**:
   - Implement **Redis** for caching frequently accessed tasks.
   - Use **Rate Limiting** to prevent brute-force attacks and API abuse.
   - Separate environments (Dev, Staging, Prod) using distinct `.env` files.
2. **Frontend Optimization**:
   - Implement **React Query** for better data fetching and caching state.
   - Use **Component Lazy Loading** to reduce the initial bundle size.
   - Add comprehensive Unit/Integration tests with **Jest** and **React Testing Library**.
3. **Infrastructure**:
   - Deploy the backend as a **Serverless function** (e.g., Vercel/AWS Lambda) or in a **Docker container**.
   - Use a managed MongoDB service like **Atlas** with proper indexing.
   - Implement **CDNs** for serving static frontend assets.

## 🛠️ Setup Instructions

1. **Backend**:
   - `cd server`
   - `npm install`
   - Create a `.env` file with `PORT`, `MONGODB_URI`, and `JWT_SECRET`.
   - `npm run dev`
2. **Frontend**:
   - `cd client`
   - `npm install`
   - `npm run dev`
