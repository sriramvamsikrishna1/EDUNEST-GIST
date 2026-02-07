# EduNest - Intelligent Classroom Management

EduNest is an AI-powered full-stack application for managing classrooms, attendance, and student engagement. It features real-time QR attendance, room-code based class joining, and Generative AI for lesson planning and student summaries.

## 🚀 Quick Start

### 1. Prerequisites
- Node.js (v18 or newer)
- npm

### 2. Installation
```bash
npm install
```

### 3. Running the Server & Client
This command starts **both** the backend API and the frontend React application in parallel.
```bash
npm run dev
```
- **Frontend & Backend access:** `http://localhost:5000`

### 4. Database
- The application uses a local SQLite database: `edunest.db`.
- The database is **automatically created and seeded** with demo data on the first run.
- **Seed Data:**
  - **Faculty:** Dr. Anil Kumar, Dr. Priya Sharma
  - **Students:** Sriram V, Likitha R
  - **Room Code:** `CSE201` is pre-configured for the "Data Structures" class.

## 📂 Project Structure
- `client/` - React frontend code.
- `server/` - Express backend and database logic.
- `shared/` - Shared TypeScript schemas (Zod/Drizzle) for type safety.
- `docs/` - Detailed documentation and demo flows.

## 🔑 Demo Login
- **Student:** No password required for dev login (select role "Student").
- **Faculty:** No password required for dev login (select role "Faculty").

See `docs/demo-flow.md` for a step-by-step guide on how to present the application.
