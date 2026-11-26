# Reviewer guide

CreatorJobs connects freelance creative talent with hiring teams. Use this
walkthrough to see the application, then trace a workflow into its source and
tests. All screenshots come from the local app with synthetic fixtures.

## Product walkthrough

### Find a job and apply

Talent can filter jobs by role, platform, and work arrangement. On a job detail
page, an internal application can include portfolio links and answers to the
recruiter's screening questions. Submitted applications appear in the talent
workspace. [Job board preview](../README.md#creatorjobs)

### Review applications and coordinate hiring

Recruiters can group applications by stage in the Pipeline. The inbox shows
a candidate's rate, experience, portfolio, and conversation alongside the job
brief. Internal stages and notes are private to the recruiter. Shared outcomes
are visible to both participants.

![Recruiter inbox showing a candidate submission, portfolio items, interview controls, and private notes](screenshots/recruiter-workspace.png)

### Prepare a job draft with Bea

Recruiters can paste a job brief or supply a supported public URL. The import
flow prepares a private draft. Bea asks focused questions about unresolved
details before handing off to the Post Job editor for review and explicit
publication. [AI feature guide](AI_FEATURES.md)

![Draft Assistant showing a sample imported brief and a clarification question](screenshots/draft-assistant.png)

*This screen uses a deterministic import fixture.*

## Code reading path

| Follow a workflow | Start in the UI and backend | Verify behavior |
| --- | --- | --- |
| Discover jobs | [Jobs page](../app/jobs/page.tsx) · [Jobs API](../backend/app/api/v1/routers/jobs.py) · [Search API](../backend/app/api/v1/routers/search.py) | [Search contracts](../tests/deepSearchContract.test.mjs) · [Public visibility tests](../backend/tests/test_public_account_visibility.py) |
| Apply and manage candidates | [Applications workspace](../components/you/ApplicationsWorkspace.tsx) · [Messaging service](../backend/app/services/messaging_service.py) | [Application lifecycle](../backend/tests/test_application_end_to_end.py) · [Recruiter and talent browser tests](../tests/e2e/qa/qa-personas.spec.ts) |
| Review and publish a draft | [Draft Assistant](../components/import-job/assistant/DraftAssistantCanvas.tsx) · [Post Job form](../components/PostJobPage.tsx) · [Import service](../backend/app/services/job_import_service.py) | [Import readiness tests](../backend/tests/test_job_import_readiness.py) · [Publish and reopen browser tests](../tests/e2e/qa/import-job-publish.spec.ts) |

### Engineering decisions

- Public listing eligibility is applied before search counts, ranking, and
  pagination. Authorized participants keep access to their private history.
  [Visibility policy](../backend/app/repositories/public_visibility.py) · [Implementation commit](https://github.com/guhanp09/bytesized-careers/commit/b7c5744466458712486e70b51cbb2f2c07db00fe)
- Email intent is saved with the domain transaction. When production delivery
  is paused, the outbox keeps queued messages for later processing.
  [Outbox design](NOTIFICATIONS.md) · [Pause and resume tests](../backend/tests/test_email_production_pause.py) · [Implementation commit](https://github.com/guhanp09/bytesized-careers/commit/0cef0842ff9c9fe09b6e768a6e755db00b9e944e)

## Try the workflow locally

Start both apps, seed sample listings, and verify two synthetic accounts
through the local email inbox. [Local setup](local-auth-testing.md)

1. In one browser profile, sign in as a recruiter. Create a job at `/post-job`,
   add screening questions, and publish using the internal application option.
2. In another browser profile, sign in as talent. Find the listing at `/jobs`
   and submit an application with screening answers.
3. Open `/applications` on both accounts. Review the submission in the recruiter
   Pipeline and follow the conversation from both sides.

The manual flow works without provider credentials. The local QA harness provides
fixed personas and deterministic import cases. [QA scenarios](../QA_PERSONA_TESTING.md) ·
[Import fixture walkthrough](../tests/e2e/qa/import-visual-qa.spec.ts)

## Continue reading

- Request flow, persistence, and subsystem boundaries. [Architecture](ARCHITECTURE.md)
- Current release gates and verification evidence. [Execution ledger](PRODUCTION_READINESS_EXECUTION.md) · [Engineering handoff](PRODUCTION_READINESS_HANDOFF.md)
- Test recipes and their scope. [CI evidence](../.github/workflows/README.md)
- Setup, operations, and historical design notes. [Documentation index](README.md)
