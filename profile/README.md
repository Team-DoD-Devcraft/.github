# Team DoD

**Engineering Collaboration | Modular Microservices | Learning Platform**

**Team DoD** is a university software engineering team building **DevCraft**, a modular learning platform designed for interactive lessons, guided coding, debugging practice, progress tracking, technical blogs, and mentorship.

---

## Our Project — DevCraft

DevCraft is structured as a React + TypeScript frontend integrated with independent Express + MongoDB microservices and centralized Docker orchestration.

| Module | Repository | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | `devcraft` | React + TypeScript UI integrating all platform modules |
| **Authentication** | `devcraft-auth-backend` | Shared identity, RS256 JWT signing & JWKS (`Port 5000`) |
| **Theory Dojo** | `devcraft-theory-dojo-backend` | Lessons, checkpoints, puzzle grading & XP (`Port 5001`) |
| **Guided Workspace** | `devcraft-guided-workspace-backend` | Guided coding projects and step workflows (`Port 5002`) |
| **Debug Arena** | `devcraft-debug-arena-backend` | Debugging challenges and practice sessions (`Port 5003`) |
| **Blogs & Community** | `devcraft-blogs-backend` | Articles, community publishing & reading flows (`Port 5004`) |
| **Mentorship & AI** | `devcraft-mentorship-backend` | Mentorship sessions and AI guidance (`Port 5005`) |
| **Infrastructure** | `devcraft-infrastructure` | Docker Compose, scripts, and deployment documentation |

---

## Technology Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend Services:** Node.js, Express.js, Zod validation
- **Database:** MongoDB Atlas (one isolated logical database per microservice)
- **Authentication:** Asymmetric `RS256` / `ES256` JWT verification
- **Infrastructure & Quality:** Docker, Docker Compose, GitHub Actions CI, ESLint, Prettier, Jest

---

## Engineering Standards

- GitHub Flow branching (`feature/*`, `fix/*`) and mandatory Pull Request reviews
- Automated linting, formatting, tests, and secret hygiene checks in CI
- Isolated database ownership (`devcraft_<service>`) with least-privilege DB users
- Private vulnerability reporting via GitHub Security Advisories (`SECURITY.md`)
