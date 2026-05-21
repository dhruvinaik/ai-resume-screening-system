# AI-Powered Resume Screening & Candidate Evaluation System

An intelligent platform for recruiters to manage jobs, automatically parse uploaded candidate resumes, and rank them using mock AI metrics against required job skills.

## Architecture & Tech Stack

This project uses a modern mono-repo structure with a Node.js backend and a React frontend.

- **Frontend:** React (Vite), Zustand (State), Axios, Lucide React (Icons). Styled with premium Vanilla CSS Glassmorphism.
- **Backend:** Node.js, Express, TypeScript, Prisma (ORM for SQLite/PostgreSQL), Multer (File upload), JWT (Authentication).
- **Database:** SQLite (embedded via Prisma) for ease of testing. Can easily be switched to PostgreSQL.

## Core Features Implemented

- JWT Based Authentication (Recruiter Login & Registration)
- AI File Uploading & Parsing Simulation
- Match Scoring Engine (simulated AI)
- Job Listings Dashboard
- Candidate Management per Job
- Premium UI Aesthetics

## How to Run locally

### Backend
1. `cd backend`
2. `npm install`
3. `npx prisma db push`
4. `npm run dev`

### Frontend 
1. `cd frontend`
2. `npm install`
3. `npm run dev`

Open your browser to `http://localhost:5173`.
Register an account, create a sample job, and upload a PDF or Docx resume.
