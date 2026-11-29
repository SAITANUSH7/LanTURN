# LanTURN

> **AI-powered career and placement platform** for students, institutions, and employers.

LanTURN combines career roadmaps, job discovery, recruitment workflows, professional networking, interview preparation, AI-assisted resume tools, campus placement drives, and real-time notifications in a full-stack Node.js application.

**Live deployment:** https://lanturn-production.up.railway.app

## What is included

- Student profiles, resumes, skills, Career DNA, and saved jobs
- Career AIsle roadmaps across many technology and industry domains
- Job search, external job ingestion, matching, applications, and employer kanban workflows
- Professional feed, connections, direct messages, endorsements, and notifications
- Mock interviews, STAR answer evaluation, ATS resume analysis, and career coaching
- Campus placement drives and platform-wide placement analytics
- Skill Arena assessments, medals, streaks, and campus leaderboards
- Optional multi-provider AI gateway with deterministic fallback behavior
- English, Hindi, and Telugu interfaces
- Installable PWA, server-sent events, Docker, and deployment configuration

## Technology

- **Backend:** Node.js, Express, native `node:sqlite`, JWT, Zod, Helmet, and Express Rate Limit
- **Shipped frontend:** Vanilla JavaScript ES modules, HTML, CSS, PWA, and server-sent events
- **Optional frontend:** React 18, Vite, Tailwind CSS, TanStack Query, and Recharts
- **Native acceleration:** Optional C++ module for matching and search
- **NLP assistance:** Optional Python NLP sidecar
- **Testing:** Node test runner, Playwright, and axe-core accessibility checks

## Project structure

```text
LanTURN/
├── public/                 # Shipped SPA, CSS, JavaScript, PWA assets
├── frontend/               # Optional React/Vite frontend
├── src/
│   ├── routes/             # Express API route modules
│   ├── ai/                 # AI provider and generation services
│   ├── data/               # Static and taxonomy data
│   ├── db.js               # SQLite schema and database access
│   ├── seed.js             # Demo data seeding
│   └── ...                 # Auth, matching, notifications, metrics, and utilities
├── services/nlp/           # Optional Python NLP service
├── native/                 # Optional C++ acceleration module
├── test/                   # Node.js unit and integration tests
├── e2e/                    # Playwright end-to-end tests
├── docs/                   # Architecture, AI, and deployment documentation
├── scripts/                # Benchmarks and maintenance scripts
├── server.js               # Server entry point
├── Dockerfile              # Container build
├── docker-compose.yml      # Local container orchestration
└── package.json            # Backend scripts and dependencies
```

## Quick start

### Requirements

- Node.js 22.5 or newer
- npm
- A modern browser

### Install

```bash
git clone https://github.com/SAITANUSH7/LanTURN.git
cd LanTURN
npm install
```

### Configure

Copy the example environment file:

```bash
cp .env.example .env
```

Review `.env.example` for database, authentication, seeding, AI provider, email, push notification, and security settings.

For local development, the application can run without external AI providers: deterministic fallback behavior is used when provider credentials are absent.

### Seed demo data

```bash
npm run seed
```

This creates demo users, jobs, roadmaps, posts, applications, and other sample platform data.

### Run

The normal setup uses one process. Express serves the API and the shipped SPA from the same origin:

```bash
npm start
```

Open http://localhost:3000.

For watch mode:

```bash
npm run dev
```

### Optional React frontend

The React frontend is an additional application under `frontend/`:

```bash
cd frontend
npm install
npm run dev
```

The Vite development server runs at http://localhost:5173 and proxies API requests to port 3000.

To build it:

```bash
npm run build:frontend
```

## Demo accounts

Demo accounts are available when demo seeding is enabled. Never use public demo credentials in a production deployment.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@lanturn.local` | `Admin@12345` |
| Employer | `hr@examplecorp.test` | `Demo@12345` |
| Student | `student.one@example.test` | `Demo@12345` |
| Student | `student.two@example.test` | `Demo@12345` |
| Student | `student.three@example.test` | `Demo@12345` |

## Architecture

LanTURN uses an Express API gateway and a SQLite-backed application model.

- The default frontend is the vanilla SPA in `public/`.
- API routes are organized by feature under `src/routes/`.
- `src/app.js` assembles middleware and application behavior.
- `src/db.js` initializes and accesses the SQLite database.
- `src/seed.js` provides demo and test data.
- `src/realtime.js` supports server-sent events and live updates.
- `src/ai/` contains provider integrations and AI fallback logic.
- Optional native and NLP services accelerate or enrich matching and text analysis.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for implementation details.

## API and feature areas

The backend includes route modules for:

- Authentication and account management
- Student profiles and student tools
- Jobs, applications, bookmarks, and external listings
- Employer operations and candidate recommendations
- Career roadmaps and career maps
- Mock interviews
- Networking and engagement
- Placement drives
- Skill Arena and leaderboards
- AI services and diagnostics
- Admin operations and platform metrics

## Docker

Build and start the containerized application:

```bash
docker compose up -d
```

The app is available at http://localhost:3000. SQLite data and uploaded files are stored in the Docker volume configured by `docker-compose.yml`.

For provider-specific deployment instructions, see [`docs/DEPLOY.md`](docs/DEPLOY.md).

## Testing

Run the Node.js test suite:

```bash
npm test
```

Run lint checks:

```bash
npm run lint
```

To apply available lint fixes:

```bash
npm run lint:fix
```

Run Playwright end-to-end tests:

```bash
npx playwright install chromium
npm run e2e
```

Run benchmark scripts:

```bash
npm run bench
npm run bench:native
```

## Optional native and NLP modules

The application remains usable when optional modules are unavailable.

Build the native C++ module:

```bash
npm run build:native
```

The Python NLP sidecar is under `services/nlp/`. Configuration and operational details are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — system architecture and implementation
- [`docs/AI.md`](docs/AI.md) — AI providers and fallback behavior
- [`docs/DEPLOY.md`](docs/DEPLOY.md) — deployment guidance
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — development workflow
- [`SECURITY.md`](SECURITY.md) — vulnerability reporting

## Design system

The shipped UI uses `public/css/lanturn.css` and its interactive behavior is organized in `public/js/`. A component showcase is available at `/design-system.html` on a running instance.

## Security

Change the default admin password and disable demo seeding before public deployment. Review `.env.example` and [`docs/DEPLOY.md`](docs/DEPLOY.md) for production settings.

Report security vulnerabilities privately as described in [`SECURITY.md`](SECURITY.md).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for setup, coding conventions, and pull request requirements.

## License

The repository includes a proprietary [`LICENSE`](LICENSE).