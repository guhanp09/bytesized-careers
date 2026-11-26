# Documentation index

## Explore CreatorJobs

- See the job board, recruiter workspace, and AI-assisted draft workflow. [Product walkthrough](REVIEWER_GUIDE.md#product-walkthrough)
- Trace core workflows from the interface to backend services and tests. [Code reading path](REVIEWER_GUIDE.md#code-reading-path)
- Understand request flow, persistence, and key design decisions. [Architecture](ARCHITECTURE.md)
- Explore the separate ByteSized Careers waitlist. [Early-access project](EARLY_ACCESS.md)

## Run and verify

- Run the Next.js and FastAPI apps with a disposable database and synthetic data. [Local setup](local-auth-testing.md)
- Find contribution and security reporting instructions. [Contributing](../CONTRIBUTING.md) · [Security](../SECURITY.md)
- Review test configuration and published verification evidence. [CI workflows](../.github/workflows/README.md) · [Publication checkpoint](PORTFOLIO_PUBLICATION.md)

## Subsystem design

- [AI features and roadmap](AI_FEATURES.md)
- [Job import workflow](AI_JOB_IMPORT_UNIFIED_FLOW.md)
- [Notifications and email outbox](NOTIFICATIONS.md)
- [Backend configuration](../backend/README.md)
- [Outbound fetch audit](PRODUCTION_READINESS_OUTBOUND_FETCH.md)
- [Information architecture](CREATORJOBS_INFORMATION_ARCHITECTURE.md)

## Release readiness

CreatorJobs is pre-launch. The ledger records acceptance criteria and validation
scope for each release gate.

| Document | What it covers |
| --- | --- |
| [Execution ledger](PRODUCTION_READINESS_EXECUTION.md) | Open items, dependencies, and acceptance criteria |
| [Engineering handoff](PRODUCTION_READINESS_HANDOFF.md) | Latest checkpoint and dated verification evidence |
| [Release roadmap](PRODUCTION_RELEASE_ROADMAP.md) | Release milestones and proposed features |

## Operations

- [Incident response](INCIDENT_RESPONSE.md) and [tabletop](INCIDENT_TABLETOP.md)
- [Credential rotation](CREDENTIAL_ROTATION.md)
- [Alerts](OPERATIONS_ALERTS.md)
- [Legal inventory](LEGAL_SURFACE_INVENTORY.md)

## Historical plans

Consult the release ledger for current decisions. Earlier planning documents
record how the design and release process evolved.
[Beta launch readiness](BETA_LAUNCH_READINESS.md) ·
[Post-beta roadmap](POST_BETA_ROADMAP.md) ·
[Early readiness](PRODUCTION_READINESS.md) ·
[Deployment notes](../DEPLOYMENT.md)
