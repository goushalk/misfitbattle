# CSSBattle Backend --- Go Rewrite

> **Status:** Migration planning / implementation not yet started\
> **Source system:** Django 4.2.7 + Django REST Framework\
> **Target system:** Go backend with PostgreSQL, a separate background
> worker, and the existing React frontend.

This repository is intended to become a complete Go replacement for the
current CSSBattle competition backend. The migration must preserve the
existing application's observable behavior, data, permissions,
competition rules, and frontend-facing API contracts unless a change is
explicitly approved.

## Table of contents

-   [Project goals](#project-goals)
-   [Existing system](#existing-system)
-   [Migration principles](#migration-principles)
-   [Target technology](#target-technology)
-   [Target architecture](#target-architecture)
-   [Functional modules](#functional-modules)
-   [Background processing](#background-processing)
-   [Data and migration strategy](#data-and-migration-strategy)
-   [API compatibility](#api-compatibility)
-   [Security requirements](#security-requirements)
-   [Reliability and performance](#reliability-and-performance)
-   [Development setup](#development-setup)
-   [Configuration](#configuration)
-   [Testing strategy](#testing-strategy)
-   [Deployment](#deployment)
-   [Migration workflow](#migration-workflow)
-   [Known source issues and verification
    items](#known-source-issues-and-verification-items)
-   [License](#license)

## Project goals

1.  Replace the Django API and its supporting background processing with
    Go.
2.  Keep PostgreSQL as the primary relational database.
3.  Preserve existing user, challenge, team, submission, session, audit,
    and competition data.
4.  Keep the React frontend working during migration; avoid frontend
    changes unless the existing contract is inconsistent or a change is
    approved.
5.  Preserve endpoint paths, HTTP methods, request formats, response
    formats, status codes, pagination, authentication semantics, and
    permission rules.
6.  Reimplement the submission rendering and scoring pipeline without
    running expensive work in HTTP request handlers.
7.  Reimplement operational capabilities currently provided by Django
    Admin, management commands, middleware, and Celery tasks.
8.  Make the Go implementation testable, observable, secure, and
    deployable independently of Django.

**Non-goal:** mechanically translate Python syntax into Go. The target
should use idiomatic Go while preserving application behavior.

## Existing system

The uploaded source archive contains these Django applications:

  -----------------------------------------------------------------------
  Application                         Existing responsibility
  ----------------------------------- -----------------------------------
  `users`                             Custom participant identity,
                                      signup/signin/signout, profile, HTP
                                      verification, sessions, login
                                      attempts, personal statistics,
                                      admin dashboards and
                                      session/security management

  `challenges`                        Challenge CRUD, release/lock state,
                                      slugs, difficulty, palette and
                                      image assets

  `submissions`                       Competition submissions, status
                                      lifecycle, code
                                      validation/sanitization, rendering,
                                      similarity scoring, retries,
                                      comparison/detail endpoints,
                                      competition state and health
                                      endpoint

  `teams`                             Two-person teams, invite codes,
                                      membership operations, team
                                      dashboard, challenge claims,
                                      activity timeline and public
                                      profile

  `leaderboard`                       Competition leaderboard calculation

  `practice`                          Practice mode, practice
                                      submissions/history/leaderboard,
                                      official solutions and solution
                                      publishing

  `announcements`                     Announcement listing, creation,
                                      deletion, pinning and read tracking

  `notifications`                     User notification listing, read
                                      state and deletion

  `auditlog`                          Audit event recording and
                                      administrative audit listing

  `security`                          API security middleware, security
                                      incidents, blocked IPs, alerts and
                                      security notification services

  `exports`                           CSV exports and final competition
                                      report
  -----------------------------------------------------------------------

The project also contains project-level middleware, Celery
configuration, Gunicorn and Nginx configuration, static robots policy,
media handling, and a GeoLite2 country database.

### Existing route prefixes

The source router mounts these prefixes:

  -----------------------------------------------------------------------
  Prefix                              Area
  ----------------------------------- -----------------------------------
  `/api/auth/`                        Identity, authentication, profile,
                                      sessions and admin user/security
                                      operations

  `/api/challenges/`                  Challenge operations

  `/api/submissions/`                 Submission operations, competition
                                      controls, comparison, retry and
                                      health

  `/api/teams/`                       Team operations

  `/api/leaderboard/`                 Competition leaderboard

  `/api/announcements/`               Announcements

  `/api/audit/`                       Audit logs

  `/api/practice/`                    Practice operations

  `/api/export/`                      Competition exports

  `/api/notifications/`               Notifications

  `/admin/`                           Django admin in the source
                                      application

  `/robots.txt`                       Static crawler policy

  `/media/`                           Development media serving in Django
  -----------------------------------------------------------------------

The Go implementation must derive the exact
route/method/permission/response contract from the source views,
serializers, routers and tests. The prefix table is not a substitute for
that contract inventory.

## Migration principles

-   **Behavior before refactoring:** document what Django does before
    deciding whether it should change.
-   **Compatibility first:** preserve frontend contracts and existing
    data.
-   **Incremental replacement:** migrate one bounded module or workflow
    at a time.
-   **Dual-run verification:** where practical, compare Django and Go
    results before switching traffic.
-   **No destructive database changes:** do not rename, drop, or
    reinterpret production columns without an explicit migration plan
    and backup.
-   **Explicit domain rules:** encode competition state, team
    membership, submission limits, retry behavior and permissions in
    testable services.
-   **Safe background jobs:** jobs must be retryable, observable,
    idempotent where possible, and protected against duplicate
    processing.
-   **Document deviations:** record every intentional difference from
    Django.
-   **No guessed contracts:** when the source code does not establish
    behavior, mark it unresolved and inspect the relevant implementation
    or ask the product owner.

## Target technology

The following is the proposed Go stack. These are target design choices,
not dependencies already present in the Python source.

  -----------------------------------------------------------------------
  Concern                             Proposed technology
  ----------------------------------- -----------------------------------
  Language                            Go (current stable release selected
                                      at implementation start)

  HTTP routing                        Chi

  PostgreSQL driver                   pgx

  Query generation                    sqlc

  Schema migrations                   golang-migrate

  Request validation                  go-playground/validator plus
                                      explicit domain validation

  Password hashing                    Argon2id for new credentials, with
                                      a verified migration/compatibility
                                      strategy for existing Django hashes

  Token/session auth                  Implement the source system's
                                      actual token/session contract; do
                                      not assume JWT

  HTML sanitization                   bluemonday, configured to match the
                                      required HTML/CSS submission policy

  Configuration                       Environment variables; optional
                                      dotenv loading for local
                                      development

  Logging                             `log/slog` with structured fields

  API tests                           Go `testing`, `httptest`, and
                                      PostgreSQL integration tests

  Background jobs                     Redis-backed Go worker/queue,
                                      selected and documented during
                                      implementation

  Browser rendering                   Playwright browser automation,
                                      preferably through a dedicated
                                      renderer process/service

  Deployment                          Docker, Nginx reverse proxy, system
                                      service/container orchestration
  -----------------------------------------------------------------------

### Authentication warning

The uploaded Django settings configure DRF `TokenAuthentication` and add
`SessionAuthentication` in debug mode. The README in the source archive
says JWT, but that does not match the inspected settings. The Go rewrite
must inspect `users/views.py`, token creation, session middleware and
frontend behavior, then preserve the real production contract. Do not
silently replace token auth with JWT.

### Password compatibility warning

Django's password hashes cannot be assumed to be compatible with
Argon2id configuration in Go. Existing users must not be forced into
password resets without an approved plan. Investigate Django's
configured password hasher and implement a verified hash-check/upgrade
strategy, or retain a compatible authentication bridge during migration.

## Target architecture

The intended runtime has two independently deployable processes:

-   **API process:** handles HTTP requests, authentication, validation,
    database transactions and enqueueing work.
-   **Worker process:** consumes asynchronous jobs such as submission
    rendering, heatmap scoring, retries, scheduled maintenance and other
    verified background tasks.

A renderer may be isolated as a dedicated process/service if required
for browser sandboxing, resource limits or operational safety.

### Proposed repository layout

``` text
cssbattle-backend/
├── cmd/
│   ├── api/
│   │   └── main.go
│   ├── worker/
│   │   └── main.go
│   └── migrate/
│       └── main.go
├── internal/
│   ├── config/
│   ├── http/
│   │   ├── router/
│   │   ├── middleware/
│   │   ├── response/
│   │   └── pagination/
│   ├── database/
│   │   └── queries/
│   ├── platform/
│   │   ├── auth/
│   │   ├── password/
│   │   ├── storage/
│   │   ├── renderer/
│   │   ├── heatmap/
│   │   ├── htp/
│   │   ├── mail/
│   │   └── geoip/
│   ├── modules/
│   │   ├── users/
│   │   ├── challenges/
│   │   ├── submissions/
│   │   ├── teams/
│   │   ├── leaderboard/
│   │   ├── practice/
│   │   ├── announcements/
│   │   ├── notifications/
│   │   ├── auditlog/
│   │   ├── security/
│   │   └── exports/
│   └── worker/
│       ├── queue/
│       ├── jobs/
│       └── scheduler/
├── migrations/
├── queries/
├── tests/
│   ├── contract/
│   ├── integration/
│   └── fixtures/
├── deployments/
│   ├── docker/
│   └── nginx/
├── docs/
│   ├── architecture/
│   ├── api-contracts/
│   └── operations/
├── .env.example
├── Dockerfile
├── compose.yaml
├── sqlc.yaml
├── go.mod
└── README.md
```

Each module should follow a consistent internal separation where it is
useful:

-   `handler.go`: HTTP transport and status mapping.
-   `service.go`: business rules and orchestration.
-   `repository.go`: database operations.
-   `dto.go`: request/response structures.
-   `validation.go`: input/domain validation.
-   `routes.go`: module route registration.
-   `*_test.go`: unit and integration tests.

Avoid creating abstractions that do not add testability or isolate a
real dependency.

## Functional modules

### 1. Users and authentication

Reimplement the custom user model and all user-facing behavior:

-   HTP ID as the participant identifier; no Django username field is
    present.
-   HTP ID, name, email, college, department and profile-completion
    state.
-   Admin/staff/superuser distinctions.
-   Signup and signin aliases (`signup`/`register`, `signin`/`login`).
-   Signout aliases (`signout`/`logout`).
-   Current-user endpoint.
-   Profile completion and profile update.
-   Password reset behavior.
-   HTP participant verification integration.
-   Personal statistics and heartbeat.
-   Active user session, session timeout and invalidation.
-   Login attempt records and suspicious-login alerts.
-   IP and user-agent tracking.
-   Admin dashboard, session management, login-attempt listing, force
    logout, alert resolution and session cleanup.
-   Profile-completion enforcement middleware.

Preserve the source's exact authentication mechanism and credential
semantics after verification.

### 2. Challenges

Reimplement:

-   Challenge list and detail.
-   Admin-only create, update and delete.
-   Title, slug and description.
-   HTML and CSS boilerplate.
-   Palette validation (`#RRGGBB` values in the source).
-   Preview image and ground-truth image storage.
-   Points and difficulty (`easy`, `medium`, `hard`).
-   Release and lock state.
-   Slug generation and uniqueness.
-   Challenge release management command behavior.
-   Challenge filtering, searching, ordering and pagination where
    configured.

### 3. Submissions and competition processing

Reimplement the full submission lifecycle:

-   Submission creation and listing.
-   User-specific and administrator views.
-   Challenge/user filtering routes exposed by the ViewSet.
-   HTML/CSS input limits and code-length calculation.
-   Sanitization behavior.
-   Submission ownership and permissions.
-   Competition active/paused/ended checks.
-   Team-related submission rules.
-   Manual submission count and auto-save behavior.
-   Status lifecycle: `queued`, `rendering`, `scoring`, `completed`,
    `failed`.
-   Rendered PNG storage and URL behavior.
-   Ground-truth image selection with preview-image fallback.
-   Similarity score and comparison result.
-   Retry endpoint and rejudge management command.
-   Recovery management command.
-   Submission comparison and detail endpoints.
-   Submission health endpoint.
-   Competition status, pause, resume and extension controls.
-   Notifications and audit events generated by submission/competition
    actions.

### 4. Teams

Reimplement:

-   Team creation with a unique six-character invite code.
-   Two-person team constraints.
-   Team name normalization and validation.
-   Invite-code joining.
-   Leave and go-solo behavior.
-   My-team and team dashboard.
-   Public team profile.
-   Challenge claim and unclaim.
-   Team activity timeline.
-   Team membership and challenge-claim uniqueness rules.
-   Transaction safety for simultaneous join/leave/claim requests.

### 5. Leaderboard

Reimplement the exact source ranking algorithm:

-   Participant/team aggregation as currently implemented.
-   Score calculation and tie-breaking.
-   Submission eligibility and status filtering.
-   Competition-specific ranking behavior.
-   Query optimization and pagination/response format.
-   Cache behavior, if any, and cache invalidation.
-   Consistency with exports and practice leaderboard where applicable.

Do not invent ranking rules; extract them from `leaderboard/services.py`
and related views.

### 6. Practice

Reimplement:

-   Practice status.
-   Practice mode toggle.
-   Practice submission creation and processing.
-   Unlimited practice attempts as described by the model.
-   Practice submission history by challenge.
-   Practice leaderboard.
-   Official solution retrieval.
-   Admin publishing of official solutions.
-   Separation between practice submissions and competition
    scoring/ranking.

Verify whether practice submissions use the same renderer and heatmap
service, and whether they share or differ in sanitization and retry
behavior.

### 7. Announcements

Reimplement:

-   Announcement list and visibility/expiry behavior.
-   Announcement type: `info`, `warning`, `success`, `urgent`.
-   Create and delete operations.
-   Pin/unpin behavior, including the single-pinned-announcement rule.
-   Mark one read and mark all read.
-   Per-user read tracking.
-   Permissions and audit/notification side effects.

### 8. Notifications

Reimplement:

-   Notification listing.
-   Notification types used by the source.
-   Mark-read behavior.
-   Delete behavior.
-   User ownership checks.
-   Creation from submission, challenge, competition and announcement
    events.
-   Ordering and unread-state behavior.

### 9. Audit log

Reimplement:

-   Event types and event payload fields.
-   User/team/challenge context.
-   IP address and user-agent capture.
-   Before/after values where recorded.
-   Audit event creation from all relevant business actions.
-   Admin audit listing and filters.
-   Retention/export policy if one exists or is later approved.

### 10. Security

Reimplement the actual source security behavior, including:

-   API security middleware.
-   Bot protection middleware.
-   Request fingerprint middleware.
-   Suspicious pattern detection.
-   SQL injection/path traversal/endpoint enumeration detection.
-   Rate-limit detection and automated-tool detection.
-   Security incident persistence.
-   Blocked IP records and active/permanent/temporary block semantics.
-   Security alerts and email/WhatsApp notification integrations where
    enabled.
-   Admin security dashboard and alert resolution.
-   Daily security summary command.
-   Rate limiting for anonymous, authenticated, auth and login traffic.
-   Safe handling of trusted proxy headers and client IP addresses.

Security middleware must be tested carefully to avoid blocking
legitimate competition traffic.

### 11. Exports and reports

Reimplement each source export:

-   Leaderboard CSV.
-   Teams CSV.
-   Participants CSV.
-   Submissions CSV.
-   Challenge scores CSV.
-   Final competition report.
-   Correct authorization.
-   Correct column names, ordering, encoding and downloadable response
    headers.

### 12. Platform and operational behavior

Reimplement or deliberately replace:

-   CORS policy.
-   HTTPS/security headers.
-   Request size limits and timeouts.
-   Pagination defaults and filtering/search/ordering semantics.
-   Static `robots.txt` response.
-   Media file storage and serving.
-   Health/readiness endpoints.
-   Structured logs.
-   Graceful shutdown.
-   Database connection pool limits.
-   Admin functionality currently available in Django Jazzmin/admin.
-   Management commands and scheduled tasks.
-   Nginx reverse-proxy behavior.

## Background processing

The source uses Celery with Redis configuration and a submission task.
The Go rewrite must preserve the job semantics, not necessarily Celery
itself.

### Submission processing state machine

``` text
queued
  |
  v
rendering
  |
  v
scoring  (only when a usable reference image exists)
  |
  v
completed

Any unrecoverable failure -> failed
Recoverable failure -> queued -> retry
```

The source task attempts retries with delays and marks submissions
failed after the retry limit. The exact retry count, delay schedule,
permanent-error classification and error messages must be verified
against the complete source implementation and preserved or explicitly
changed.

### Worker requirements

-   Separate worker executable/process.
-   Durable queue backed by Redis or an approved alternative.
-   Job payload validation.
-   Duplicate-job protection/idempotency.
-   Bounded concurrency.
-   Per-job timeout and cancellation.
-   Retry policy with backoff.
-   Dead-letter/failed-job visibility.
-   Graceful worker shutdown.
-   Job metrics and structured logs.
-   Database status updates that cannot leave submissions permanently
    stuck.
-   Recovery/rejudge operations.
-   Browser-renderer isolation and resource limits.
-   Heatmap client timeout and error classification.

### Rendering and scoring

The existing submission renderer uses Playwright. The scoring client
calls an external heatmap API. Preserve:

-   HTML/CSS composition rules.
-   Challenge boilerplate behavior.
-   Browser viewport and screenshot dimensions.
-   Browser launch/runtime dependencies.
-   Render timeout.
-   Maximum rendered image size.
-   Output file naming and storage paths/URLs.
-   Ground-truth image fallback behavior.
-   Heatmap request payload and response parsing.
-   Similarity score precision and valid range.
-   Difference-image behavior if returned.
-   Failure semantics when rendering or scoring fails.

Do not assume that sanitizing HTML alone makes browser rendering safe.
Rendering must run with strict process/container isolation, restricted
network access, resource limits and no access to application secrets.

## Data and migration strategy

PostgreSQL remains the target database. Before implementation:

1.  Identify the actual production database engine and version. The
    source settings support PostgreSQL when `USE_POSTGRES=True` and
    otherwise fall back to SQLite.
2.  Capture the complete schema from Django migrations and the live
    database.
3.  Inventory every table, index, unique constraint, foreign key,
    default, nullability rule and delete behavior.
4.  Identify Django-managed tables such as auth tokens, sessions and
    content types that are relevant to the actual deployed system.
5.  Decide whether Go will use the existing table names and columns
    directly or introduce a staged schema migration.
6.  Back up the database and verify restoration.
7.  Test import/migration against a copy of production data.
8.  Reconcile row counts and representative records after migration.
9.  Keep rollback possible until Go has passed production verification.

The Go implementation should not run schema migrations automatically on
every API startup. Use an explicit migration command or deployment step.

## API compatibility

Create an API contract inventory from the actual source. For every
endpoint record:

-   HTTP method and path.
-   Authentication requirement.
-   Permission rule.
-   Request headers and body.
-   Query parameters.
-   Response body and field types.
-   Success status code.
-   Error status codes and error shape.
-   Pagination format.
-   Filtering/search/ordering behavior.
-   Side effects (database writes, queue jobs, notifications, audit
    events).
-   Rate-limit behavior.

Use golden/contract tests to compare Django and Go responses for
equivalent fixtures. Preserve field names and nullable behavior. Avoid
changing integer IDs, timestamp formats, decimal precision or URL
formats without a compatibility decision.

## Security requirements

-   Never commit secrets, API keys, passwords, database credentials or
    production `.env` files.
-   Use parameterized SQL through pgx/sqlc.
-   Enforce authentication and authorization at the server boundary.
-   Validate ownership on every user-scoped resource.
-   Hash passwords using a documented, secure and migration-compatible
    strategy.
-   Rate-limit login, registration, password reset and submission
    endpoints.
-   Enforce request body/code size limits.
-   Sanitize according to a documented allowlist; do not treat
    sanitization as the only renderer security boundary.
-   Restrict CORS to approved frontend origins in production.
-   Enforce TLS at the reverse proxy and correctly configure trusted
    proxy handling.
-   Set secure response headers.
-   Avoid leaking stack traces, secrets or internal service responses.
-   Audit security-sensitive administrative actions.
-   Protect exports and admin routes.
-   Ensure temporary files and rendered images cannot be used for path
    traversal or arbitrary file access.

## Reliability and performance

-   Configure and monitor PostgreSQL pool size, idle connections and
    connection lifetime.
-   Add indexes only after reviewing query plans and source indexes.
-   Use transactions for multi-step team, submission and
    competition-state changes.
-   Avoid N+1 queries.
-   Add bounded worker concurrency and queue backpressure.
-   Apply timeouts to database and external-service calls.
-   Expose liveness and readiness separately.
-   Track request latency, error rate, queue depth, job duration, render
    failures and heatmap failures.
-   Load-test realistic competition traffic before claiming a
    concurrency target.
-   Do not claim support for 1,000+ concurrent users until verified with
    a documented test profile and results.

## Development setup

The exact commands below are the intended Go workflow; they become
executable after the corresponding files and configuration are
implemented.

### Prerequisites

-   Go (version pinned in `go.mod`).
-   PostgreSQL.
-   Redis (if selected for the worker queue).
-   Docker and Docker Compose (recommended for local dependencies).
-   Playwright browser/runtime dependencies for the rendering worker.
-   Access to the HTP verification and heatmap services when testing
    those integrations.

### Clone and configure

``` bash
git clone <repository-url>
cd cssbattle-backend
cp .env.example .env
```

Populate `.env` with local values. Never use production secrets in local
development.

### Start dependencies

``` bash
docker compose up -d postgres redis
```

The actual service names and compose file must match the implemented
deployment configuration.

### Run migrations

``` bash
go run ./cmd/migrate up
```

### Run the API

``` bash
go run ./cmd/api
```

### Run the worker

``` bash
go run ./cmd/worker
```

### Run tests

``` bash
go test ./...
```

Integration tests should use a dedicated test database and must never
run destructive operations against production.

## Configuration

The final `.env.example` must document every supported variable.
Expected categories include:

  -----------------------------------------------------------------------
  Category                            Example variables
  ----------------------------------- -----------------------------------
  Application                         `APP_ENV`, `APP_ADDR`, `LOG_LEVEL`

  HTTP                                `READ_TIMEOUT`, `WRITE_TIMEOUT`,
                                      `IDLE_TIMEOUT`,
                                      `MAX_REQUEST_BODY_BYTES`

  Database                            `DATABASE_URL`, `DB_MAX_CONNS`,
                                      `DB_MIN_CONNS`,
                                      `DB_MAX_CONN_LIFETIME`

  Redis/queue                         `REDIS_URL`, `QUEUE_NAME`,
                                      `WORKER_CONCURRENCY`

  Authentication                      token/session secrets and expiry
                                      settings, only after source
                                      behavior is verified

  CORS                                `FRONTEND_URL`, allowed origins

  HTP integration                     `HTP_API_URL`, `HTP_API_KEY`,
                                      request timeout

  Heatmap                             `HEATMAP_API_URL`,
                                      `HEATMAP_API_TIMEOUT`

  Renderer                            `RENDER_TIMEOUT`,
                                      `MAX_RENDERED_IMAGE_SIZE`, browser
                                      executable/runtime settings

  Storage                             `MEDIA_ROOT` or object-storage
                                      configuration

  Email                               SMTP host, port, username,
                                      password, sender

  Security                            rate limits, session timeout, alert
                                      settings, trusted proxies

  GeoIP                               optional GeoIP database path if the
                                      feature is retained
  -----------------------------------------------------------------------

Names are provisional until configuration is implemented. Keep
`.env.example` synchronized with the configuration parser.

## Testing strategy

### Unit tests

-   Domain validation and state transitions.
-   Password/hash compatibility.
-   Token/session validation.
-   Team name normalization and invite-code generation.
-   Challenge palette and slug validation.
-   Submission code limits and sanitization.
-   Competition pause/resume/extension calculations.
-   Leaderboard scoring and tie-breaking.
-   CSV generation.
-   Security detection rules.

### Integration tests

-   PostgreSQL repositories and transactions.
-   Authentication and session lifecycle.
-   Every module's read/write operations.
-   Queue enqueue/consume/retry behavior.
-   Renderer and heatmap clients using controlled test doubles.
-   Media storage and URL generation.
-   Notifications and audit side effects.

### Contract tests

-   Compare endpoint methods, status codes, headers and JSON shapes
    against Django.
-   Test unauthenticated, authenticated, owner, non-owner, admin and
    invalid-input cases.
-   Test pagination, filtering, ordering and aliases.
-   Test competition state boundaries and submission limits.

### Operational tests

-   API and worker graceful shutdown.
-   Worker crash/restart and job recovery.
-   Redis/database outage behavior.
-   Renderer timeout and oversized output.
-   Heatmap timeout/unavailable behavior.
-   Backup and restore.
-   Load and soak tests.

## Deployment

The target deployment should include:

1.  Go API process.
2.  Go worker process.
3.  PostgreSQL.
4.  Redis/queue if selected.
5.  Isolated browser-rendering runtime.
6.  Nginx reverse proxy.
7.  Persistent media storage.
8.  TLS certificate and renewal.
9.  Log collection and monitoring.
10. Database backup and restore procedure.

Deployment must support a staged cutover:

-   Django remains available while Go is tested.
-   Go is deployed without receiving all production traffic.
-   Contract/smoke tests run against Go.
-   Traffic is shifted gradually where infrastructure permits.
-   Rollback to Django remains documented and tested.
-   Django is retired only after data, jobs, media and operational
    workflows are accounted for.

## Migration workflow

Work through `TODO.md` in order. It is intentionally granular: complete
one checkbox, verify it, commit it, then move to the next. Do not skip
ahead just because a later module looks easier.

Recommended implementation order:

1.  Source audit and contract documentation.
2.  Target repository, configuration and infrastructure.
3.  Database schema/repository foundation.
4.  Authentication and user/session behavior.
5.  Challenges.
6.  Teams.
7.  Submission pipeline and worker.
8.  Competition state and leaderboard.
9.  Practice.
10. Announcements and notifications.
11. Audit and security.
12. Exports and admin operations.
13. Compatibility, load testing, deployment and cutover.

## Known source issues and verification items

These are observations from the uploaded archive and must be resolved
before or during the source-audit phase:

-   The source README claims JWT, but `backend/settings.py` configures
    DRF `TokenAuthentication`, with `SessionAuthentication` additionally
    enabled in debug mode. The real deployed behavior must be confirmed.
-   `users/models.py` contains unresolved Git merge conflict markers
    around comments/docstrings. The intended model behavior must be
    checked against migrations and the deployed schema.
-   `submissions/tasks.py` also contains unresolved merge conflict
    markers around the task documentation/backoff constant. The actual
    retry implementation must be reconciled before porting.
-   The settings support SQLite by default and PostgreSQL when
    `USE_POSTGRES=True`; confirm which database the deployed application
    actually uses.
-   The source has more functionality than the short README endpoint
    list describes, including teams, practice, announcements,
    notifications, audit, security, exports, sessions and admin
    operations.
-   Existing tests in several app `tests.py` files are minimal or empty;
    the rewrite needs a new, comprehensive test suite.
-   Verify the exact deployed frontend contract. Do not assume the
    README endpoint list is complete or current.
-   Verify whether the GeoLite2 database and geolocation code are
    actively used; the session model comments indicate location features
    may be disabled.
-   Verify external HTP, heatmap, email and WhatsApp integrations, their
    credentials, timeouts and failure expectations.
-   Verify actual production media storage paths and whether files are
    local, mounted or externally stored.
-   The archive does not establish the live production schema,
    production secrets, deployed service topology or traffic profile.
    These must be obtained from the deployment owner rather than
    guessed.

## License

The original source README declares MIT. Confirm that the repository
includes the applicable license text and that all third-party assets and
dependencies are compatible before redistributing the rewritten project.
