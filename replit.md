# EduNest - AI-Powered Classroom Platform

## Overview

EduNest is a full-stack AI-powered classroom web application built for managing academic events, sessions, and attendance. The platform supports two user roles (Faculty and Student) with features including AI-assisted session creation, QR-based attendance tracking with geo-location verification, and intelligent session reviews.

**Core Features:**
- Role-based access (Faculty/Student) with Replit Auth integration
- AI-powered event creation that extracts subject, topic, and learning outcomes from natural language
- QR code generation for secure, time-limited attendance marking
- Geo-location verification for attendance
- Session review with AI-generated summaries and improvement suggestions

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: 
  - TanStack React Query for server state
  - Zustand for client-side role persistence
- **UI Components**: shadcn/ui (Radix UI primitives with Tailwind CSS)
- **Styling**: Tailwind CSS with custom theme variables for dark/light mode
- **Animations**: Framer Motion for UI transitions
- **Build Tool**: Vite with path aliases (@/, @shared/, @assets/)

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript (ESM modules)
- **API Design**: RESTful endpoints defined in `shared/routes.ts` with Zod validation
- **Authentication**: Replit Auth (OpenID Connect) with session-based auth via connect-pg-simple
- **AI Integration**: OpenAI-compatible API through Replit AI Integrations

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: `shared/schema.ts` and `shared/models/`
- **Migrations**: Drizzle Kit (`drizzle-kit push`)
- **Key Tables**: users, sessions (auth), events, attendance, conversations, messages

### Key Design Decisions

1. **Shared Schema Pattern**: Database schema and API route definitions live in `shared/` directory, enabling type-safe contracts between frontend and backend.

2. **Role Management**: User roles (faculty/student) are persisted client-side via Zustand with localStorage. The users table has a role column but role selection happens after auth.

3. **Replit Integrations**: Pre-built modules in `server/replit_integrations/` provide audio processing, chat, image generation, and batch processing capabilities.

4. **QR Attendance Flow**: Faculty generates unique QR codes with expiration; students scan and submit with geo-coordinates for validation.

## External Dependencies

### Database
- PostgreSQL (via `DATABASE_URL` environment variable)
- Drizzle ORM for type-safe queries
- connect-pg-simple for session storage

### Authentication
- Replit Auth (OpenID Connect)
- Environment variables: `ISSUER_URL`, `REPL_ID`, `SESSION_SECRET`

### AI Services
- OpenAI-compatible API via Replit AI Integrations
- Environment variables: `AI_INTEGRATIONS_OPENAI_API_KEY`, `AI_INTEGRATIONS_OPENAI_BASE_URL`
- Used for: event parsing, session reviews, chat, image generation, speech-to-text

### Third-Party Libraries
- **react-qr-code**: QR code generation for attendance
- **date-fns**: Date formatting and manipulation
- **zod**: Runtime type validation for API contracts
- **passport**: Authentication middleware integration