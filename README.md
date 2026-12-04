# HireSphere — Applicant Tracking System (MERN Stack)

**Connecting Talent with Opportunity.**

HireSphere is a full-stack Applicant Tracking System (ATS) built using the MERN stack — MongoDB, Express.js, React.js, and Node.js.

It provides three role-based portals: Candidate, Recruiter, and Admin. The platform helps candidates discover jobs and manage applications, recruiters manage job postings and applicants, and administrators monitor and manage the overall recruitment process.

## Live Demo & Deployment Links

| Service | Link |
|---|---|
| Live Frontend (Vercel) | https://hire-shpere-durs.vercel.app/ |
| Backend API (Render) | https://hireshpere.onrender.com |
| API Health Check | https://hireshpere.onrender.com/api/health |
| GitHub Repository | https://github.com/manojsaini2428-cyber/HireShpere |

> Replace `YOUR_VERCEL_URL` and `YOUR_RENDER_URL` with your actual deployed URLs.

## Features

### Candidate Portal
- User registration and login
- Candidate profile management
- Resume upload
- Browse and search jobs
- Apply for available jobs
- Save jobs for later
- Track application status
- Interview management
- Real-time notifications

### Recruiter Portal
- Recruiter authentication
- Company profile management
- Create, update, and manage job postings
- View candidate applications
- Review candidate resumes
- Manage application status
- Schedule interviews
- Provide candidate feedback

### Admin Portal
- Admin dashboard
- Manage users and recruiters
- Manage companies
- Manage job postings
- Monitor applications
- Recruitment analytics
- Reports and platform management

### Technical Features
- MERN Stack Architecture
- JWT Authentication
- Role-Based Access Control (RBAC)
- RESTful APIs
- MongoDB and Mongoose
- Redux Toolkit for state management
- Axios API integration
- Socket.IO real-time notifications
- Multer file uploads
- MongoDB aggregation analytics
- PDF offer letter generation
- Responsive user interface

## Technology Stack

| Frontend | Backend | Database & Tools |
|---|---|---|
| React.js | Node.js | MongoDB |
| Vite | Express.js | Mongoose |
| Redux Toolkit | JWT | MongoDB Atlas |
| Axios | Socket.IO | Git & GitHub |
| Tailwind CSS | Multer | Vercel |
| Lucide React | REST APIs | Render |

## Project Structure

```text
HireSphere/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── utils/
│   ├── seed.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   └── redux/
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example
│
└── README.md
```

## Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js
- npm
- MongoDB Atlas account or local MongoDB
- Git

### 1. Clone Repository

```bash
git clone https://github.com/manojsaini2428-cyber/HireShpere.git
cd HireShpere
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file using `.env.example` and configure the required environment variables.

Example configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
```

Add any other variables required by your backend configuration.

Start the backend:

```bash
npm run dev
```

Backend runs locally at:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
VITE_ASSETS_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Frontend runs locally at:

```text
http://localhost:5173
```

## API Health Check

The backend provides a health-check endpoint:

```http
GET /api/health
```

Expected response:

```json
{
  "success": true,
  "message": "HireSphere API is running"
}
```

## Deployment

HireSphere uses **Vercel for frontend hosting** and **Render for backend hosting**.

### 1. Backend Deployment — Render

Platform: https://render.com/

Steps:

1. Open Render and sign in.
2. Select New → Web Service.
3. Connect the HireSphere GitHub repository.
4. Configure the backend service:

| Setting | Value |
|---|---|
| Service Type | Web Service |
| Root Directory | backend |
| Runtime | Node |
| Build Command | npm install |
| Start Command | npm start |

5. Add the backend environment variables in Render:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=your_vercel_frontend_url
```

Add any additional environment variables required by the backend.

6. Deploy the service.
7. Copy the generated Render URL.

Backend URL example:

```text
https://your-backend-name.onrender.com
```

Health-check URL:

```text
https://your-backend-name.onrender.com/api/health
```

**Important:** The backend should listen on `process.env.PORT || 5000`. Render provides the production port automatically.

### 2. Frontend Deployment — Vercel

Platform: https://vercel.com/

Steps:

1. Open Vercel and sign in.
2. Select Add New → Project.
3. Import the HireSphere GitHub repository.
4. Configure the frontend:

| Setting | Value |
|---|---|
| Framework Preset | Vite |
| Root Directory | frontend |
| Build Command | npm run build |
| Output Directory | dist |
| Install Command | npm install |

5. Open Environment Variables.
6. Add the following variables:

```env
VITE_API_URL=https://your-backend-name.onrender.com/api
VITE_ASSETS_URL=https://your-backend-name.onrender.com
```

Replace the example backend URL with your actual Render URL.

7. Save the environment variables.
8. Deploy the project.

**Important:** If an environment variable already exists, edit its value