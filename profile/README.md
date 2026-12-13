# Team DoD

**Engineering Collaboration | Modular Microservices | Learning Platform**

**Team DoD** is a university software engineering team building **DevCraft**, a modular learning platform designed for interactive lessons, guided coding, debugging practice, progress tracking, technical blogs, and mentorship.

---

## Our Project — DevCraft

DevCraft uses a React + TypeScript frontend integrated with modular Express + MongoDB microservices and centralized Docker orchestration. Repositories below clearly distinguish active implementations from planned/in-progress modules:

| Module | Target Repository | Status | Responsibility |
| :--- | :--- | :--- | :--- |
| **Frontend** | `devcraft` | **Active (Implemented)** | React + TypeScript UI integrating platform modules |
| **Theory Dojo** | `devcraft-theory-dojo-backend` | **Active (Reference Implementation)** | Lessons, checkpoints, puzzle grading & atomic XP (`Port 5001`) |
| **Infrastructure** | `devcraft-infrastructure` | **Prepared (Ready to Publish)** | Central Docker Compose, scripts & operational docs |
| **Guided Workspace** | `devcraft-guided-workspace-backend` | **In Progress / Mapping Pending** | Guided coding sessions & workspace workflows (`Port 5002`) |
| **Mentorship & AI** | `devcraft-mentorship-backend` | **Early Scaffold / Mapping Pending** | Mentorship booking & AI workflows (`Port 5005`) |
| **Authentication** | `devcraft-auth-backend` | **Planned** | Shared identity, RS256 JWT signing & JWKS (`Port 5000`) |
| **Debug Arena** | `devcraft-debug-arena-backend` | **Planned** | Debugging challenges and practice sessions (`Port 5003`) |
| **Blogs & Community** | `devcraft-blogs-backend` | **Planned** | Technical articles and community workflows (`Port 5004`) |

---

## Technology Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend Services:** Node.js, Express.js, Zod validation
- **Database:** MongoDB Atlas (isolated logical database per service)
- **Authentication:** Asymmetric `RS256` / `ES256` JWT verification
- **Infrastructure & Quality:** Docker, Docker Compose, GitHub Actions CI, ESLint, Prettier, Jest

---

## Engineering Standards

- GitHub Flow branching (`feature/*`, `fix/*`) and Pull Request reviews linked to Jira
- Automated ESLint, Prettier, test suites, and secret-pattern scanning in CI
- Isolated database ownership (`devcraft_<service>`) with least-privilege DB users
- Private vulnerability reporting via GitHub Security Advisories (`SECURITY.md`)
