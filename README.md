# AI Code Review Assistant

> A full-stack automated code review platform combining **Stage 1 Static AST Analysis** and **Stage 2 AI Semantic Reasoning** to detect syntax flaws, security risks, code smells, and cyclomatic complexity—paired with automated technical documentation generation and an interactive analytics dashboard.

![Node.js](https://img.shields.io/badge/Node.js-24_LTS-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-4.21-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Native-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Monaco Editor](https://img.shields.io/badge/Monaco-Editor-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-F72585?style=for-the-badge)

---

## Screenshots

### Analytics Dashboard
Real-time code quality KPIs, historical score progression area charts, and language distribution analytics with dark/light theme support.

![Analytics Dashboard](docs/images/dashboard-overview.jpg)

### Review Studio & Code Workspace
VS Code-powered Monaco Editor supporting multiple programming languages, starter templates, snippet persistence, and one-click multi-stage analysis.

![Review Studio & Code Workspace](docs/images/review-studio.jpg)

### Static Analysis Results & Severity Filtering
Detailed AST inspection breakdown with letter-grade quality scoring, severity filters (`Error`, `Warning`, `Info`), inline remediation hints, report copying, and JSON export.

![Static Analysis Results](docs/images/static-analysis-results.jpg)

### Multi-File Source Upload
Drag-and-drop multi-file uploader supporting `.js`, `.jsx`, `.ts`, `.tsx`, `.py`, `.java`, `.cpp`, `.html`, and `.css` with automatic language detection.

![Multi-File Upload](docs/images/file-upload.jpg)

### Authentication Workstation
JWT-backed sign-in and registration interface with password recovery and one-click demo access.

![Authentication Screen](docs/images/login-page.jpg)

---

## Key Features

### 1. Two-Stage Automated Code Review Pipeline
- **Stage 1 — Static AST Analysis (`espree` & language parsers)**:
  - Detects syntax errors with exact line and column reporting.
  - Flags deprecated `var` usage, unused variables, loose equality (`==` / `!=`), dangerous `eval()` calls, hardcoded secrets/credentials, duplicate code blocks, and formatting issues.
  - Interactive line-jump navigation that focuses the Monaco Editor directly on flagged lines.
  - Severity filtering, one-click fix copying, summary report copying, and JSON report download.
- **Stage 2 — AI Semantic Review & Refactoring**:
  - Generates an executive summary and plain-English explanation of code behavior and control flow.
  - Identifies logic bugs, edge cases, naming improvements, and performance optimizations.
  - Produces refactored code suggestions with one-click copy support.
  - Supports external LLM API integration (`OPENAI_API_KEY` / `GEMINI_API_KEY`) with a built-in local semantic fallback engine so reviews work offline out of the box.

### 2. Cyclomatic Complexity & Code Smell Metrics
- Computes file-level and function-level **Cyclomatic Complexity** ($M = E - N + 2P$) with risk classification (`Low Risk`, `Moderate Risk`, `High Risk`).
- Tracks Lines of Code (LOC), source lines, comment lines, function counts, and class counts.
- Detects architectural code smells including long methods, deep nesting, and parameter bloat.

### 3. Automated Technical Documentation Generator
- Extracts functions, classes, and Express REST endpoints directly from source files.
- Generates formatted **JSDoc** / **Python Docstring** blocks and API endpoint tables.
- Compiles a complete technical specification with one-click **Markdown export (`.md`)**.

### 4. Review History, Search & Analytics
- Persists submitted snippets, reviews, and findings in native **SQLite** (`node:sqlite`).
- Filter audit history by keyword search, language, review type, or minimum score.
- Inspect full past review findings in a modal viewer or manage/delete historical logs.
- Interactive **Recharts** visualizations on the dashboard for score progression and language volume.

### 5. Security & User Workspace
- Authentication with `bcryptjs` password hashing and `jsonwebtoken` (JWT) bearer sessions.
- Account registration, profile updates, password change, and token-based password reset flow.
- Light and Dark theme switching persisted across sessions.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router, Vite, Tailwind CSS, Monaco Editor (`@monaco-editor/react`), Recharts, Lucide Icons |
| **Backend** | Node.js, Express, Native SQLite (`node:sqlite`), JWT (`jsonwebtoken`), `bcryptjs`, Multer |
| **Analysis Engines** | `espree` JavaScript/TypeScript AST parser, Python & general pattern analyzers, complexity & doc generators |
| **Deployment** | Docker, Render (`render.yaml`), Vercel (`client/vercel.json`) |

---

## Project Structure

```text
AI_Code_review_assistant/
├── client/                     # React + Vite frontend application
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/         # AppLayout, Navbar, Sidebar, background effects
│   │   │   └── review/         # StaticAnalysisResults, AIReviewResults, ComplexityDashboard, DocGeneratorView
│   │   ├── context/            # AuthContext & ThemeContext
│   │   └── pages/              # Dashboard, ReviewStudio, History, Settings, Auth pages
│   ├── tailwind.config.js
│   ├── vercel.json
│   └── vite.config.js
├── server/                     # Express + SQLite backend API
│   ├── src/
│   │   ├── config/             # JWT configuration
│   │   ├── controllers/        # Auth & profile controllers
│   │   ├── db/                 # Native SQLite schema & initialization
│   │   ├── middleware/         # Auth, validation, error handling
│   │   ├── routes/             # Auth, upload/snippets, reviews, GitHub scope routes
│   │   ├── services/           # staticAnalyzer, aiReviewer, complexityAnalyzer, docGenerator
│   │   └── server.js           # Express app entrypoint
│   ├── tests/                  # Automated end-to-end test suites
│   └── .env.example
├── docs/                       # Reference specifications & README screenshots
├── Dockerfile
├── render.yaml
└── package.json
```

---

## API Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check |
| `POST` | `/api/auth/register` | Register a new user account |
| `POST` | `/api/auth/login` | Authenticate user and issue JWT |
| `POST` | `/api/auth/forgot-password` | Generate a password reset token |
| `POST` | `/api/auth/reset-password` | Reset password using token |
| `GET` | `/api/auth/me` | Fetch authenticated user profile |
| `PUT` | `/api/auth/profile` | Update user name or password |
| `POST` | `/api/upload` | Upload up to 10 source files (`multipart/form-data`) |
| `POST` | `/api/snippets` | Save a code snippet to workspace |
| `POST` | `/api/reviews/static` | Run Stage 1 static AST analysis |
| `POST` | `/api/reviews/ai` | Run Stage 2 AI semantic review |
| `POST` | `/api/reviews/complexity` | Compute complexity metrics and code smells |
| `POST` | `/api/reviews/docs` | Generate JSDoc/Docstring & API Markdown docs |
| `POST` | `/api/reviews/full` | Run combined Static + AI + Complexity review suite |
| `GET` | `/api/reviews` | List and filter past reviews (`q`, `language`, `reviewType`, `minScore`) |
| `GET` | `/api/reviews/:id` | Get full details and findings for a specific review |
| `DELETE` | `/api/reviews/:id` | Delete a specific review |
| `DELETE` | `/api/reviews` | Clear all review history for the current user |
| `POST` | `/api/github/inspect` | Validate and inspect a GitHub repository URL |

---

## Getting Started

### Prerequisites
- **Node.js** v22+ or v24 LTS (uses built-in `node:sqlite`)
- **npm**

### 1. Clone & Install Dependencies
```bash
git clone <repository-url>
cd AI_Code_review_assistant

# Install root, backend, and frontend dependencies
npm install
npm --prefix server install
npm --prefix client install
```

### 2. Configure Environment Variables
Create `server/.env` based on `server/.env.example`:
```env
PORT=5050
NODE_ENV=development
JWT_SECRET=change_this_to_a_secure_secret
OPENAI_API_KEY=your_openai_or_gemini_api_key_here
```
> **Note:** Leaving `OPENAI_API_KEY` as a placeholder or unset will automatically activate the built-in semantic review engine so all features remain functional locally without an external API key.

### 3. Run in Development Mode
```bash
# Starts both the Express API server and Vite React frontend concurrently
npm run dev
```
- **Frontend**: `http://localhost:5174` (proxied to backend API configured in `client/vite.config.js`)
- **Backend API**: `http://localhost:5050/api`
- On the `/login` page, use **One-Click Demo Login** or register a new account to begin reviewing code immediately.

### 4. Production Build
```bash
npm run build
npm start
```

---

## Automated Tests

Run the full backend integration test suite (covering authentication, file uploads, GitHub URL validation, static AST rules, AI review, complexity calculation, documentation extraction, review history filtering, and validation errors):

```bash
npm test
```
Or run directly:
```bash
node server/tests/run_tests.js
```

---

## Deployment

- **Docker**: Build and serve using the included `Dockerfile` (`NODE_ENV=production`, port `5000`).
- **Render**: Deploy directly using `render.yaml` with persistent disk storage mounted at `/app/server/data` for SQLite.
- **Vercel**: Frontend routing and rewrite configuration provided in `client/vercel.json`.

---

## Additional Documentation
- [API Documentation](docs/API_DOCUMENTATION.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [Deployment Guide](docs/DEPLOYMENT_GUIDE.md)
- [Sample Test Cases](docs/SAMPLE_TEST_CASES.md)
- [UI Wireframes](docs/WIREFRAMES.md)

---

## License
Distributed under the **MIT License**.
