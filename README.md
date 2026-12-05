# CreatorJobs

CreatorJobs is the pre-launch hiring marketplace behind ByteSized Careers. I founded ByteSized Careers to help creative job seekers meet freelance recruiters whose requirements fit their skills and goals.

**Hundreds signed up for early access.** I run a concierge matching service for those users. I compare the candidate’s role preferences and the recruiter’s brief, then make the introduction when the requirements align.

**[Read the founder case study](https://guhanp09.github.io/project-portfolio/bytesized-careers/)** · [Try the matching tutorial](https://guhanp09.github.io/project-portfolio/bytesized-careers/#tutorial) · [Live early access](https://bytesizedcareers.com/early-access)

[![ByteSized Careers case study showing the concierge matching exercise](https://guhanp09.github.io/project-portfolio/assets/previews/bytesized-careers.png)](https://guhanp09.github.io/project-portfolio/bytesized-careers/)

I designed and built job posting, portfolios, application review and interview coordination for the self-serve marketplace. The separate early-access app captures role interests and contact preferences through a resumable, email-verified flow.

[Product walkthrough](docs/REVIEWER_GUIDE.md#product-walkthrough) · [Run locally](docs/local-auth-testing.md) · [Browse the source](#repository-map)

## What you can do

| Workflow | What the app supports |
| --- | --- |
| Find work | Filter creator jobs, build a public portfolio, answer screening questions, and track applications. |
| Hire talent | Write and publish a job brief, browse talent profiles, and review applicants in the recruiter Pipeline. |
| Coordinate hiring | Use an application-linked conversation to message, schedule interviews, and share next steps. Recruiters can record private notes and stages. |
| Prepare a job draft | Start from pasted text or a supported public URL, resolve missing details with the Draft Assistant, and review the draft before publishing. |

Explore the [recruiter workspace and Draft Assistant screens](docs/REVIEWER_GUIDE.md#product-walkthrough).

![CreatorJobs job board with search filters and sample roles for video editors and podcast producers](docs/screenshots/job-discovery.png)

*Job discovery on the local app with synthetic listings.*

## Architecture

```mermaid
flowchart LR
    Browser["Browser"] --> Web["Next.js · React · TypeScript"]
    Web --> API["FastAPI · Domain services"]
    Browser -. Existing API calls .-> API
    API --> DB["SQLAlchemy · PostgreSQL"]
```

FastAPI enforces permissions and workflow transitions. The recruiter Pipeline
and talent application history share the same underlying application records.
Manual and AI-assisted posting share the same editor and publish action.
The architecture guide follows those flows through the application.
[Architecture guide](docs/ARCHITECTURE.md)

## Repository map

| Path | What to look for |
| --- | --- |
| [`app/`](app/) and [`components/`](components/) | Next.js pages, API routes, and product UI |
| [`lib/`](lib/) | Typed API clients, validation, and frontend data adapters |
| [`backend/app/`](backend/app/) | FastAPI routers, domain services, and repositories |
| [`backend/alembic/`](backend/alembic/) | Database migrations |
| [`tests/`](tests/) and [`backend/tests/`](backend/tests/) | Frontend contracts, Playwright journeys, and backend behavior |
| [`fixtures/creator_scenarios/`](fixtures/creator_scenarios/) | Deterministic scenarios for development and testing |
| [`docs/`](docs/README.md) | Architecture, local setup, engineering decisions, and release plans |

The reviewer guide pairs key workflows with their implementation and regression
tests. [Code reading path](docs/REVIEWER_GUIDE.md#code-reading-path)

## Run locally

Use **Node.js 24**, **Python 3.12**, and **uv**. The local walkthrough runs the
Next.js and FastAPI apps with disposable SQLite data and an email verification
inbox. Browsing, manual posting, and applications work without paid provider
credentials. [Local setup and demo walkthrough](docs/local-auth-testing.md)

## Validation

<details>
<summary>Run local checks</summary>

Run the frontend checks from the repository root.

```bash
npx tsc --noEmit
npm run lint
node --test --experimental-strip-types tests/*.test.mjs
npm run build:release
```

Run backend checks from `backend/` after completing local setup.

```bash
APP_ENV=test DATABASE_URL=sqlite+aiosqlite:///:memory: .venv/bin/python -m pytest
.venv/bin/ruff check app tests
APP_ENV=test DATABASE_URL=sqlite+aiosqlite:///:memory: .venv/bin/python -m alembic heads
```

Run these browser suites sequentially from the repository root because they
share build output.

```bash
npx playwright install
npm run test:e2e
npm run test:e2e:qa
npm run test:e2e:a11y
```

</details>

PostgreSQL migration and concurrency checks use a dedicated harness.
[CI workflows](.github/workflows/README.md) ·
[PostgreSQL harness](backend/scripts/test_interaction_status_postgres.sh)

## Project status

**Pre-launch.** The release ledger tracks remaining work on browser credential
isolation, durable AI processing, and production infrastructure.
[Release ledger](docs/PRODUCTION_READINESS_EXECUTION.md) ·
[Roadmap](docs/PRODUCTION_RELEASE_ROADMAP.md) ·
[AI feature details](docs/AI_FEATURES.md)

ByteSized Careers also has a standalone early-access waitlist.
[Waitlist project and source](docs/EARLY_ACCESS.md)

Maintained by **Guhan Purushothaman**.
