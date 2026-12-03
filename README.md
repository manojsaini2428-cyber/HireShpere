# HireSphere — Applicant Tracking System (MERN Stack)

HireSphere is a full-stack Applicant Tracking System (ATS) built with **MongoDB, Express.js, React.js, and Node.js**. It supports three role-based portals (**Candidate**, **Recruiter**, and **Admin**), validated REST APIs, real-time notifications via Socket.IO, file uploads with Multer, MongoDB aggregation analytics, and PDF offer letter generation.

## Project Structure

```
HireSphere/
├── backend/
│   ├── config/          # MongoDB connection
│   ├── controllers/     # Auth, Candidate, Company, Job, Application, Interview, Feedback, Admin, Report
│   ├── middleware/      # JWT auth, RBAC, Multer upload validation, express-validator, error handler
│   ├── models/          # 11 Mongoose schemas with indexes & validation
│   ├── routes/          # Modular Express REST routes
│   ├── uploads/         # Stored resumes (PDF), avatars, company logos
│   ├── utils/           # ApiError, asyncHandler, notify, logActivity, skillMatch
│   ├── seed.js          # Optional CLI database seeder
│   └── server.js        # Express + Socket.IO entry point
└── frontend/
    └── src/
        ├── api/         # Axios instance & token interceptor
        ├── components/  # Reusable UI components & JobCard
        ├── context/     # ToastContext & SocketContext
        ├── hooks/       # Custom hooks (useDebounce)
        ├── pages/       # Public, Candidate, Recruiter & Admin pages
        └── redux/       # Redux Toolkit store (auth, jobs, notifications)
```

## Setup & Running Locally

### 1. Backend Setup
```bash
cd backend
cp .env.example .env
npm install
npm run seed   # Optional: creates initial Admin, Recruiter, Candidate, Company & sample Jobs
npm run dev
```

### 2. Frontend Setup
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

- Frontend runs on `http://localhost:5173`
- Backend API runs on `http://localhost:5001`
