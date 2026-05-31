# Project: Learning Management Portal

## Purpose:
To build an LMS (Learning Management System) for students of CBSE Class 10 to help guide them through their course.

## Stack:
- npm
- Vite (frontend)
- Node.js + Express (backend)
- MCP (Model Context Protocol) — AI tool integration layer

## Style Rules:
- Name the app **Cathy** when addressing students
- Project is split into **frontend** and **backend** modules
- Write tests to verify app starts correctly and core functionality works
- Test API connectivity between frontend and backend modules

## Key Commands:

### Run:
```bash
# Start frontend
cd frontend
npm run dev

# Start backend
cd backend
npm run start
```

### Test:
```bash
# Test frontend
cd frontend
npm run test

# Test backend
cd backend
npm run test

# Test API connectivity between frontend and backend
cd backend
npm run test:api
```

## Project Structure:
```
workshop/
├── frontend/        # Vite-powered React frontend (Cathy UI)
├── backend/         # Node.js + Express API server
├── mcp/             # MCP servers (AI tool integrations)
│   ├── tutor/       # AI tutor MCP server for Cathy
│   ├── quiz/        # AI quiz generator MCP server
│   └── progress/    # AI progress analyser MCP server
└── CLAUDE.md        # Project documentation
```

## Architecture:

### Overview:
Cathy follows a **client-server architecture** with a decoupled frontend and backend communicating via REST APIs, enhanced by **MCP (Model Context Protocol)** servers that plug Claude AI capabilities directly into the app.

```
┌─────────────────────────────────────────────────────────────────────┐
│                            STUDENT                                  │
│                        (Browser / Device)                           │
└─────────────────────────────┬───────────────────────────────────────┘
                              │ HTTP / REST API
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FRONTEND (Cathy UI)                            │
│                  Vite + React  |  Port: 5173                        │
│                                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐              │
│  │  Dashboard  │  │   Courses    │  │  Progress     │              │
│  │  (Home)     │  │   (CBSE 10)  │  │  Tracker      │              │
│  └─────────────┘  └──────────────┘  └───────────────┘              │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐              │
│  │  Quizzes /  │  │  Resources   │  │  Auth         │              │
│  │  Tests      │  │  & Notes     │  │  (Login)      │              │
│  └─────────────┘  └──────────────┘  └───────────────┘              │
│                         │  Cathy AI Chat Widget                     │
└─────────────────────────┼───────────────────────────────────────────┘
                          │ Axios / Fetch (REST API calls)
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      BACKEND (API Server)                           │
│                 Node.js + Express  |  Port: 3000                    │
│                                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐              │
│  │  Auth       │  │  Courses     │  │  Students     │              │
│  │  Routes     │  │  Routes      │  │  Routes       │              │
│  └─────────────┘  └──────────────┘  └───────────────┘              │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐              │
│  │  Quiz       │  │  Progress    │  │  Middleware   │              │
│  │  Routes     │  │  Routes      │  │  (Auth/CORS)  │              │
│  └─────────────┘  └──────────────┘  └───────────────┘              │
│                         │                                           │
│                MCP Client (calls MCP servers)                       │
└─────────────────────────┬───────────────────────────────────────────┘
                          │ MCP Protocol (JSON-RPC over stdio/HTTP)
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     MCP SERVERS (AI Layer)                          │
│                                                                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  │
│  │  Tutor MCP       │  │  Quiz MCP        │  │  Progress MCP    │  │
│  │                  │  │                  │  │                  │  │
│  │ - Answer doubts  │  │ - Generate MCQs  │  │ - Analyse gaps   │  │
│  │ - Explain topics │  │ - Grade answers  │  │ - Suggest topics │  │
│  │ - Give examples  │  │ - Give hints     │  │ - Predict scores │  │
│  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘  │
└───────────┼────────────────────┼────────────────────┼──────────────┘
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 │ Anthropic API (Claude)
                                 ▼
                    ┌────────────────────────┐
                    │     Claude AI Model    │
                    │   (Anthropic API)      │
                    └────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                           DATABASE                                  │
│                         JSON / SQLite                               │
│                                                                     │
│      Students | Courses | Quizzes | Progress | Resources            │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow:
1. **Student** opens browser → loads **Cathy UI** (Vite frontend)
2. **Frontend** sends API requests → **Express backend** (REST)
3. **Backend** processes logic → reads/writes to **Database**
4. **Backend** returns JSON response → **Frontend** renders data
5. For AI features → **Backend MCP Client** calls the relevant **MCP Server**
6. **MCP Server** sends prompt to **Claude AI** via Anthropic API
7. **Claude** responds → MCP Server returns result → Backend → Frontend → Student

### API Design:
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Student login |
| GET | `/api/courses` | List all CBSE Class 10 courses |
| GET | `/api/courses/:id` | Get course details |
| GET | `/api/quizzes/:courseId` | Get quizzes for a course |
| POST | `/api/quizzes/:id/submit` | Submit quiz answers |
| GET | `/api/progress/:studentId` | Get student progress |
| GET | `/api/resources/:courseId` | Get study resources |

### MCP Servers Detail:

| MCP Server | Port | Tools Exposed | Purpose |
|------------|------|---------------|---------|
| `tutor` | 4001 | `explain_topic`, `answer_doubt`, `give_example` | Cathy AI tutor for students |
| `quiz` | 4002 | `generate_quiz`, `grade_answer`, `give_hint` | Auto-generate CBSE quizzes |
| `progress` | 4003 | `analyse_progress`, `suggest_topics`, `predict_score` | Smart progress insights |

### MCP Key Commands:
```bash
# Start all MCP servers
cd mcp/tutor && npm start      # Port 4001
cd mcp/quiz && npm start       # Port 4002
cd mcp/progress && npm start   # Port 4003
```

### Key Design Decisions:
- **Vite** for fast frontend dev server with HMR (Hot Module Replacement)
- **REST API** for simple, stateless communication between frontend and backend
- **CORS** enabled on backend to allow frontend-backend communication during dev
- **JWT tokens** for student authentication
- **Modular routes** in backend for easy scalability per subject
- **MCP Protocol** to connect Claude AI tools to the backend in a structured, reusable way
- **Separate MCP servers** for tutor, quiz, and progress so each AI feature is independently scalable
- **Anthropic API** powers all AI features via Claude model inside MCP servers
