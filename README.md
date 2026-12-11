# Career Bridge
# I created this project to learn the JavaScript

**A full-stack career-development platform for turning a software-career goal into a practical plan.**

Career Bridge is designed for students and early-career developers who need more than a collection of job-preparation links. It brings profile and progress tracking, resume feedback, skills assessment, interview practice, mentor discovery, webinars, and peer discussion together in one application, with separate experiences for students and mentors.

## The problem this project addresses

Preparing for a software career can mean switching between resume checkers, coding-practice sites, mentors, event listings, and community forums. That makes it difficult to see how those activities connect, identify the most important skill gaps, or keep track of the next step.

Career Bridge explores a more connected approach: start with a target role, assess current readiness, get actionable feedback, practice, and find people and events that can help. The goal is to make career preparation more structured and easier to follow—not to promise a job or replace professional advice.

## What users can do

### Students

1. Create an account and maintain a career profile.
2. Compare a resume with a target job description and review a score, breakdown, keywords, and suggestions.
3. Take a skills assessment, see a weighted readiness summary, and generate a learning roadmap.
4. Browse and filter mentors, save mentors, and request a session booking.
5. Explore webinars, practice interview questions, and read or publish forum posts.

### Mentors

- Register with a mentor role and access a role-specific dashboard.
- Create and manage webinars for students.
- Be discoverable through the mentor marketplace.

## What I built

My work on Career Bridge covers both the product experience and the full-stack implementation:

- **A two-sided application:** built student and mentor registration paths, role-aware dashboards, protected frontend routes, and shared profile experiences.
- **Authentication and account flows:** implemented registration and login with bcrypt password hashing and JWTs, plus password-reset tokens that are hashed and expire.
- **A modular backend:** organized the Express API by feature, added request validation and shared error handling, and connected the application to MongoDB through Mongoose.
- **Persistent workflows:** implemented database-backed user profiles, forum posts and comments, mentor saves and bookings, resume-analysis records, webinar registrations, and interview sessions.
- **Resume feedback:** implemented PDF text extraction and job-description comparison. The scoring service evaluates keyword and phrase overlap, measurable impact signals, resume structure, and ATS readability, then returns suggestions and missing keywords. The result can be exported as a PDF report.
- **Skills planning:** built a five-subject assessment experience, weighted readiness calculation, gap summaries, and a generated roadmap that can be downloaded as a PDF.
- **Interview evaluation foundation:** added backend DSA question endpoints and Gemini-based code evaluation with a local heuristic fallback when AI evaluation is unavailable.
- **Reusable frontend patterns:** built the React/Vite interface with role-aware navigation, reusable components, loading and empty states, and API error feedback.

These are engineering capabilities demonstrated by the repository; the status section below distinguishes backend functionality from frontend demo experiences.

## Product screenshots

The screenshots show the current application interface. Some screens use sample or demo data; see [Project status](#project-status) for implementation details.

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Career Bridge student dashboard" width="48%">
  <img src="docs/screenshots/mentor-marketplace.png" alt="Career Bridge mentor marketplace" width="48%">
  <br>
  <img src="docs/screenshots/resume-analysis.png" alt="Career Bridge resume analysis" width="48%">
  <img src="docs/screenshots/skill-gap.png" alt="Career Bridge skill-gap dashboard" width="48%">
  <br>
  <img src="docs/screenshots/mock-interview.png" alt="Career Bridge mock interview practice" width="48%">
  <img src="docs/screenshots/webinars.png" alt="Career Bridge webinars" width="48%">
  <br>
  <img src="docs/screenshots/community-forum.png" alt="Career Bridge community forum" width="48%">
  <img src="docs/screenshots/profile.png" alt="Career Bridge user profile" width="48%">
</p>

## Technology

| Area | Tools |
| --- | --- |
| Frontend | React 19, React Router, Vite, Tailwind CSS |
| Backend | Node.js, Express 5, MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcrypt |
| Documents | `pdf-parse` for resume text extraction, jsPDF for downloadable reports |
| AI evaluation | Gemini API for backend DSA code evaluation, with a local fallback |
| Realtime foundation | Socket.IO server support |

## Repository layout

```text
Career-Bridge/
├── BACKEND/                 # Express API, MongoDB models, and tests
├── FRONTEND/                # React application
├── docs/
│   └── screenshots/         # README product screenshots
├── package.json             # Convenience frontend scripts
└── README.md
```

## Run locally

### Prerequisites

- Node.js and npm
- MongoDB running locally or a MongoDB Atlas connection string
- A Gemini API key only if you want Gemini-powered DSA code evaluation through the backend interview API

### 1. Configure and start the backend

In a terminal from the repository root:

```bash
cd BACKEND
npm install
```

Create `BACKEND/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/career-bridge
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:5173

# Optional: used for Gemini-powered DSA code evaluation
GEMINI_API_KEY=your_gemini_api_key
# GEMINI_MODEL=gemini-2.0-flash
```

Start the API:

```bash
npm run dev
```

The API listens on `http://localhost:5000`. Its OpenAPI/Swagger UI is available at `http://localhost:5000/api-docs`.

### 2. Configure and start the frontend

Open a second terminal from the repository root:

```bash
cd FRONTEND
npm install
npm run dev
```

Vite starts the app at `http://localhost:5173`. The frontend defaults to the API at `http://localhost:5000`; to use another address, create `FRONTEND/.env.local`:

```env
VITE_API_URL=http://localhost:5000
```

## Useful commands

Run these from the relevant application directory.

**Frontend** (`FRONTEND/`):

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

**Backend** (`BACKEND/`):

```bash
npm run dev
npm start
npm test
npm run lint
```

## API overview

The backend exposes feature APIs under `/api`, including:

| Prefix | Purpose |
| --- | --- |
| `/api/auth` | Registration, login, and password recovery |
| `/api/user` | User profiles |
| `/api/dashboard` | Student and mentor dashboard data |
| `/api/resume` | Resume analysis |
| `/api/skill-gap` | Role-based skill-gap matching |
| `/api/ai` | Learning-plan generation |
| `/api/marketplace` | Mentor discovery, saving, and bookings |
| `/api/forum` | Community forum posts |
| `/api/webinars` | Webinar management |
| `/api/interviews` | Interview sessions, DSA questions, and code evaluation |

See the interactive API documentation at `/api-docs` when the backend is running.

## Project status

This project is a functional full-stack prototype, and its features have different levels of integration:

- **Backed by the API and MongoDB:** registration and login, profile updates, forum posts and comments, mentor listings, mentor saves and bookings, resume-analysis history, webinar registrations, and interview-session records.
- **Calculated in the frontend:** the skills assessment, weighted readiness score, and roadmap are currently handled in the browser; assessment snapshots use local storage.
- **Backend interview API:** DSA question endpoints and Gemini code evaluation are implemented. If Gemini is unavailable, the evaluator returns a heuristic fallback.
- **Frontend demo experiences:** the mock-interview screen currently uses built-in questions and sample feedback instead of calling the DSA evaluation API. The community chat panel is local UI state, not persisted or live chat.
- **Resume scoring:** resume analysis currently uses transparent, rule-based text matching and scoring; it does not call Gemini.

### Where the project could go next

- Connect the mock-interview interface to the existing DSA endpoints and show evaluated code submissions.
- Move assessment results and generated roadmaps from browser storage into authenticated API endpoints.
- Implement persisted, real-time community messaging and connect Socket.IO to the chat interface.
- Add end-to-end tests for complete student and mentor journeys, then deploy with production secrets, database access controls, and a production CORS allowlist.
- Extend the platform with scheduling, video sessions, and a fully integrated payment workflow.

These are potential next steps, not claims about features that are already complete. Production use also requires deployment-specific secrets, database access, CORS configuration, and any external service credentials.
