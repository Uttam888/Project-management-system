# Task Management System

A full-stack task management application with secure authentication and CRUD operations.

## Features

- User authentication (Sign up, Login, Logout)
- Create, read, update, and delete tasks
- Task status management (Pending/Completed)
- Row-level security ensuring users only see their own tasks
- Input validation on both frontend and backend
- TypeScript throughout the entire stack

## Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **Backend**: Node.js, Express.js, TypeScript
- **Database & Auth**: Supabase
- **Validation**: express-validator

## Prerequisites

- Node.js 18+ installed
- Supabase account
- npm or yarn

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd task-management-system
```

### 2. Backend Setup
```bash
cd backend
npm install

# Create .env file
cp .env.example .env

# Add your Supabase credentials:
# PORT=5000
# SUPABASE_URL=your_supabase_url
# SUPABASE_SERVICE_KEY=your_service_role_key
```

### 3. Frontend Setup
```bash
cd frontend
npm install

# Create .env.local file
# NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
# NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
# NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### 4. Database Setup

1. Go to your Supabase project dashboard
2. Navigate to SQL Editor
3. Run the SQL script provided in `database/schema.sql`

### 5. Run the Application

**Terminal 1 (Backend):**
```bash
cd backend
npm run dev
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
```

Visit `http://localhost:3000` to use the application.

## Project Structure

task-management-system/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── server.ts
│   ├── .env
│   └── package.json
├── frontend/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── dashboard/
│   │   └── page.tsx
│   ├── lib/
│   ├── .env.local
│   └── package.json
└── README.md

## API Endpoints

- `POST /api/tasks` - Create a new task
- `GET /api/tasks` - Get all user's tasks
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task

All endpoints require authentication via Bearer token.

## Security Features

- Row Level Security (RLS) enabled on Supabase
- JWT-based authentication
- Backend validation for all inputs
- Users can only access their own tasks

## Development Notes

- Backend runs on port 5000
- Frontend runs on port 3000

- All API requests from

- Deployement link - https://projex-plum.vercel.app/
