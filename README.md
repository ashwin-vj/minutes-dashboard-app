# 🔐 Auth Dashboard App

A full-stack user management dashboard with **JWT authentication**: React 19 on the front, a Node.js / Express REST API on the back, and MySQL for storage.

**🌐 Live demo:** https://auth-dashboard-app-taupe.vercel.app

---

## ✨ Features

- **Register & login** with passwords hashed using **bcrypt**
- **JWT-based sessions**: tokens are issued on login and verified by an auth middleware on protected routes
- **User management (CRUD)**: create, edit and delete users from the dashboard
- **Dashboard UI** with sidebar navigation and charts built with **Recharts**
- **Client-side routing** with React Router
- Clean separation of **frontend / backend** with config read from environment variables

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 19, React Router, Axios, Recharts, SCSS, React Icons |
| Backend | Node.js, Express, JSON Web Tokens, bcryptjs, CORS, dotenv |
| Database | MySQL (mysql2) |
| Hosting | Vercel |

## 📁 Project structure

```
auth-dashboard-app/
├── backend/
│   ├── config/db.js        # MySQL connection (env-based)
│   ├── routes/auth.js      # /api/auth  — register, login
│   ├── routes/users.js     # /api/users — user CRUD
│   ├── routes/middleware.js# JWT verification
│   └── server.js
└── frontend/
    └── src/components/     # Login, Dashboard, Sidebar
```

## 🔌 API

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | – | Create an account |
| POST | `/api/auth/login` | – | Log in and receive a JWT |
| GET | `/api/users` | – | List users |
| POST | `/api/users` | JWT | Create a user |
| PUT | `/api/users/:id` | JWT | Update a user |
| DELETE | `/api/users/:id` | JWT | Delete a user |

## 🚀 Run locally

```bash
# Backend
cd backend
npm install
# create a .env with DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, DB_PORT (and optionally PORT)
npm start            # http://localhost:5000

# Frontend
cd ../frontend
npm install
npm start            # http://localhost:3000
```

Create a `users` table with `id`, `name`, `email` (unique), `password` and `created_at` columns.

---

Built by **[Ashwin Vijay](https://github.com/ashwin-vj)** · [Portfolio](https://ashwinvijayw.com) · [LinkedIn](https://www.linkedin.com/in/ashwin-vijay-w/)
