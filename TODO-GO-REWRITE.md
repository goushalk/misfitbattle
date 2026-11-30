# CSSBattle Backend --- Go Rewrite TODO

> Execute this checklist **strictly one step at a time**. Finish, verify
> and commit the current task before starting the next one.\
> Do not mark a parent task complete until every child task is complete.

## Rules for using this checklist

-   [ ] Work only on the first unchecked item in sequence unless a
    blocker requires investigation.
-   [ ] Keep Django running as the behavioral reference until the Go
    replacement is verified.
-   [ ] Do not change the React frontend contract without approval.
-   [ ] Do not modify production data or schema without a backup and
    rollback plan.
-   [ ] Every endpoint must have tests for success, invalid input,
    authentication and authorization.
-   [ ] Record unresolved behavior as a question; do not invent business
    rules.
-   [ ] Commit each completed step with a small, descriptive commit
    message.

------------------------------------------------------------------------

# M0 --- Source audit and migration specification

## M0.1 --- Establish the source baseline

-   [ ] \[\[M0-S01\]\] Extract the original backend archive into a
    read-only reference directory.
-   [ ] \[\[M0-S02\]\] Record the source archive name, extraction date
    and Git commit/version if available.
-   [ ] \[\[M0-S03\]\] Read the complete Django project README and
    requirements file.
-   [ ] \[\[M0-S04\]\] Inventory every Django app and project-level
    Python module.
-   [ ] \[\[M0-S05\]\] Inventory every URL route, HTTP method and route
    alias.
-   [ ] \[\[M0-S06\]\] Inventory all Django models and their database
    table names.
-   [ ] \[\[M0-S07\]\] Inventory all serializers and request/response
    fields.
-   [ ] \[\[M0-S08\]\] Inventory all permissions and authentication
    classes.
-   [ ] \[\[M0-S09\]\] Inventory all middleware and record execution
    order.
-   [ ] \[\[M0-S10\]\] Inventory all Celery tasks, management commands
    and scheduled operations.
-   [ ] \[\[M0-S11\]\] Inventory external services, environment
    variables and credentials required.
-   [ ] \[\[M0-S12\]\] Inventory media, static files, GeoIP data and
    generated artifacts.
-   [ ] \[\[M0-S13\]\] Identify all source tests and note coverage gaps.

## M0.2 --- Resolve source ambiguities

-   [ ] \[\[M0-S14\]\] Resolve the merge conflict markers in
    `users/models.py` by determining the intended behavior.
-   [ ] \[\[M0-S15\]\] Resolve the merge conflict markers in
    `submissions/tasks.py` and verify the retry/backoff implementation.
-   [ ] \[\[M0-S16\]\] Confirm the actual production database engine:
    PostgreSQL or SQLite.
-   [ ] \[\[M0-S17\]\] Confirm the actual production authentication
    mechanism: DRF token, session, or another deployed customization.
-   [ ] \[\[M0-S18\]\] Confirm whether JWT is used anywhere in the
    deployed application or only mentioned in the README.
-   [ ] \[\[M0-S19\]\] Confirm the password hashers enabled in the
    deployed Django settings.
-   [ ] \[\[M0-S20\]\] Confirm how the React frontend stores and sends
    authentication credentials.
-   [ ] \[\[M0-S21\]\] Confirm whether GeoIP lookup is active or
    disabled.
-   [ ] \[\[M0-S22\]\] Confirm whether WhatsApp security notifications
    are active.
-   [ ] \[\[M0-S23\]\] Confirm the production media storage location and
    URL behavior.
-   [ ] \[\[M0-S24\]\] Confirm HTP verification API contract and failure
    behavior.
-   [ ] \[\[M0-S25\]\] Confirm heatmap API contract, response schema and
    failure behavior.
-   [ ] \[\[M0-S26\]\] Confirm deployed Redis/Celery topology and worker
    concurrency.
-   [ ] \[\[M0-S27\]\] Confirm current Django admin workflows that must
    survive the rewrite.

## M0.3 --- Build the compatibility specification

-   [ ] \[\[M0-S28\]\] Create an API contract document for `/api/auth/`.
-   [ ] \[\[M0-S29\]\] Create an API contract document for
    `/api/challenges/`.
-   [ ] \[\[M0-S30\]\] Create an API contract document for
    `/api/submissions/`.
-   [ ] \[\[M0-S31\]\] Create an API contract document for
    `/api/teams/`.
-   [ ] \[\[M0-S32\]\] Create an API contract document for
    `/api/leaderboard/`.
-   [ ] \[\[M0-S33\]\] Create an API contract document for
    `/api/practice/`.
-   [ ] \[\[M0-S34\]\] Create an API contract document for
    `/api/announcements/`.
-   [ ] \[\[M0-S35\]\] Create an API contract document for
    `/api/notifications/`.
-   [ ] \[\[M0-S36\]\] Create an API contract document for
    `/api/audit/`.
-   [ ] \[\[M0-S37\]\] Create an API contract document for
    `/api/export/`.
-   [ ] \[\[M0-S38\]\] Document all admin-only routes and operations.
-   [ ] \[\[M0-S39\]\] Document all middleware effects and security
    response behavior.
-   [ ] \[\[M0-S40\]\] Document pagination, filtering, searching and
    ordering defaults.
-   [ ] \[\[M0-S41\]\] Document status codes and error response formats.
-   [ ] \[\[M0-S42\]\] Document database constraints, cascades, unique
    rules and indexes.
-   [ ] \[\[M0-S43\]\] Document submission state transitions and retry
    rules.
-   [ ] \[\[M0-S44\]\] Document competition pause/resume/extension
    calculations.
-   [ ] \[\[M0-S45\]\] Document leaderboard scoring and tie-breaking
    rules.
-   [ ] \[\[M0-S46\]\] Document team membership and challenge-claim
    invariants.
-   [ ] \[\[M0-S47\]\] Create a list of unresolved product/engineering
    questions.
-   [ ] \[\[M0-S48\]\] Approve the migration scope and compatibility
    requirements.

# M1 --- Go repository and engineering foundation

## M1.1 --- Initialize the repository

-   [ ] \[\[M1-S01\]\] Create the Go rewrite repository without
    modifying the Django reference.
-   [ ] \[\[M1-S02\]\] Initialize `go.mod` with the chosen module path.
-   [ ] \[\[M1-S03\]\] Select and pin the Go toolchain version.
-   [ ] \[\[M1-S04\]\] Add `.gitignore` for Go binaries, local
    environment files, test artifacts and rendered media.
-   [ ] \[\[M1-S05\]\] Add the MIT license only after confirming the
    source license and required notices.
-   [ ] \[\[M1-S06\]\] Create the initial directory structure from the
    README.
-   [ ] \[\[M1-S07\]\] Add a minimal `cmd/api/main.go`.
-   [ ] \[\[M1-S08\]\] Add a minimal `cmd/worker/main.go`.
-   [ ] \[\[M1-S09\]\] Add a minimal `cmd/migrate/main.go`.
-   [ ] \[\[M1-S10\]\] Verify `go build ./...` succeeds.

## M1.2 --- Code quality and dependencies

-   [ ] \[\[M1-S11\]\] Add Chi router dependency.
-   [ ] \[\[M1-S12\]\] Add pgx dependency.
-   [ ] \[\[M1-S13\]\] Add sqlc tooling and configuration.
-   [ ] \[\[M1-S14\]\] Add golang-migrate tooling.
-   [ ] \[\[M1-S15\]\] Add request validation dependency if required.
-   [ ] \[\[M1-S16\]\] Add HTML sanitizer dependency.
-   [ ] \[\[M1-S17\]\] Add structured logging using `log/slog`.
-   [ ] \[\[M1-S18\]\] Add a consistent error package or error
    conventions.
-   [ ] \[\[M1-S19\]\] Add formatting and lint instructions.
-   [ ] \[\[M1-S20\]\] Add a basic CI workflow for formatting, tests and
    build.
-   [ ] \[\[M1-S21\]\] Verify `go test ./...` succeeds on the empty
    foundation.

## M1.3 --- Configuration and process lifecycle

-   [ ] \[\[M1-S22\]\] Define the application configuration structure.
-   [ ] \[\[M1-S23\]\] Implement required environment variable parsing.
-   [ ] \[\[M1-S24\]\] Implement configuration validation and fail-fast
    startup.
-   [ ] \[\[M1-S25\]\] Create `.env.example` with documented placeholder
    values.
-   [ ] \[\[M1-S26\]\] Ensure secrets are never logged.
-   [ ] \[\[M1-S27\]\] Configure structured logger levels and output.
-   [ ] \[\[M1-S28\]\] Implement HTTP server timeouts.
-   [ ] \[\[M1-S29\]\] Implement graceful API shutdown.
-   [ ] \[\[M1-S30\]\] Implement graceful worker shutdown.
-   [ ] \[\[M1-S31\]\] Add liveness endpoint.
-   [ ] \[\[M1-S32\]\] Add readiness endpoint.
-   [ ] \[\[M1-S33\]\] Test startup failure for invalid configuration.
-   [ ] \[\[M1-S34\]\] Test graceful shutdown with active requests.

# M2 --- Database foundation and schema

## M2.1 --- Database discovery

-   [ ] \[\[M2-S01\]\] Obtain a schema-only dump from the source
    database.
-   [ ] \[\[M2-S02\]\] Obtain a safe local copy or sanitized fixture
    dataset.
-   [ ] \[\[M2-S03\]\] List every source table and column.
-   [ ] \[\[M2-S04\]\] Record column types, nullability and defaults.
-   [ ] \[\[M2-S05\]\] Record primary keys and foreign keys.
-   [ ] \[\[M2-S06\]\] Record unique constraints and indexes.
-   [ ] \[\[M2-S07\]\] Record on-delete behavior for every relationship.
-   [ ] \[\[M2-S08\]\] Identify Django auth/token/session tables that
    are actually used.
-   [ ] \[\[M2-S09\]\] Identify any SQLite/PostgreSQL type differences.
-   [ ] \[\[M2-S10\]\] Create a schema relationship diagram.

## M2.2 --- PostgreSQL connection layer

-   [ ] \[\[M2-S11\]\] Implement pgx connection pool initialization.
-   [ ] \[\[M2-S12\]\] Configure pool limits and connection lifetime.
-   [ ] \[\[M2-S13\]\] Add connection health checks.
-   [ ] \[\[M2-S14\]\] Add database context timeouts.
-   [ ] \[\[M2-S15\]\] Add transaction helper conventions.
-   [ ] \[\[M2-S16\]\] Add database integration-test setup.
-   [ ] \[\[M2-S17\]\] Test pool startup and shutdown.
-   [ ] \[\[M2-S18\]\] Test transaction rollback behavior.

## M2.3 --- Schema and query generation

-   [ ] \[\[M2-S19\]\] Decide whether to preserve source table/column
    names exactly.
-   [ ] \[\[M2-S20\]\] Create the first versioned SQL migration.
-   [ ] \[\[M2-S21\]\] Implement user-related schema migration.
-   [ ] \[\[M2-S22\]\] Implement challenge-related schema migration.
-   [ ] \[\[M2-S23\]\] Implement submission-related schema migration.
-   [ ] \[\[M2-S24\]\] Implement team-related schema migration.
-   [ ] \[\[M2-S25\]\] Implement competition-state schema migration.
-   [ ] \[\[M2-S26\]\] Implement practice schema migration.
-   [ ] \[\[M2-S27\]\] Implement announcement/read schema migration.
-   [ ] \[\[M2-S28\]\] Implement notification schema migration.
-   [ ] \[\[M2-S29\]\] Implement audit-log schema migration.
-   [ ] \[\[M2-S30\]\] Implement security incident/block/alert schema
    migration.
-   [ ] \[\[M2-S31\]\] Implement session/login-attempt schema migration.
-   [ ] \[\[M2-S32\]\] Add source-equivalent indexes and constraints.
-   [ ] \[\[M2-S33\]\] Configure sqlc generation.
-   [ ] \[\[M2-S34\]\] Generate typed database methods.
-   [ ] \[\[M2-S35\]\] Add migration up/down verification.
-   [ ] \[\[M2-S36\]\] Verify schema against the source schema dump.
-   [ ] \[\[M2-S37\]\] Test migrations against an empty database.
-   [ ] \[\[M2-S38\]\] Test migrations against a restored source
    database copy.

## M2.4 --- Data migration safety

-   [ ] \[\[M2-S39\]\] Write a repeatable database backup procedure.
-   [ ] \[\[M2-S40\]\] Test restoring the backup to a separate database.
-   [ ] \[\[M2-S41\]\] Create a row-count comparison script.
-   [ ] \[\[M2-S42\]\] Create a foreign-key consistency check.
-   [ ] \[\[M2-S43\]\] Create a media-file inventory and checksum
    process.
-   [ ] \[\[M2-S44\]\] Decide how existing Django password hashes will
    be verified/upgraded.
-   [ ] \[\[M2-S45\]\] Write a dry-run data migration plan.
-   [ ] \[\[M2-S46\]\] Run data migration on a copy and reconcile
    results.
-   [ ] \[\[M2-S47\]\] Document rollback procedure.
-   [ ] \[\[M2-S48\]\] Obtain approval before any production data
    migration.

# M3 --- HTTP platform, middleware and common behavior

## M3.1 --- HTTP foundation

-   [ ] \[\[M3-S01\]\] Create the root Chi router.
-   [ ] \[\[M3-S02\]\] Add JSON request decoding.
-   [ ] \[\[M3-S03\]\] Reject malformed JSON consistently.
-   [ ] \[\[M3-S04\]\] Enforce request body size limits.
-   [ ] \[\[M3-S05\]\] Add common response helpers.
-   [ ] \[\[M3-S06\]\] Add common error response mapping.
-   [ ] \[\[M3-S07\]\] Add request ID middleware.
-   [ ] \[\[M3-S08\]\] Add structured request logging.
-   [ ] \[\[M3-S09\]\] Add panic recovery middleware.
-   [ ] \[\[M3-S10\]\] Add CORS middleware matching the production
    allowlist.
-   [ ] \[\[M3-S11\]\] Add security response headers.
-   [ ] \[\[M3-S12\]\] Configure trusted proxy handling.
-   [ ] \[\[M3-S13\]\] Implement client IP extraction safely.
-   [ ] \[\[M3-S14\]\] Add pagination parsing matching Django behavior.
-   [ ] \[\[M3-S15\]\] Add filtering/search/ordering conventions.
-   [ ] \[\[M3-S16\]\] Add robots.txt endpoint.
-   [ ] \[\[M3-S17\]\] Add media URL/serving strategy.
-   [ ] \[\[M3-S18\]\] Test common middleware ordering and behavior.

## M3.2 --- Shared platform services

-   [ ] \[\[M3-S19\]\] Implement media storage interface.
-   [ ] \[\[M3-S20\]\] Implement local media storage adapter.
-   [ ] \[\[M3-S21\]\] Implement safe generated filename handling.
-   [ ] \[\[M3-S22\]\] Implement file size and content-type validation.
-   [ ] \[\[M3-S23\]\] Implement email client abstraction.
-   [ ] \[\[M3-S24\]\] Implement external HTTP client with timeouts.
-   [ ] \[\[M3-S25\]\] Implement HTP client abstraction.
-   [ ] \[\[M3-S26\]\] Implement heatmap client abstraction.
-   [ ] \[\[M3-S27\]\] Implement optional GeoIP abstraction if retained.
-   [ ] \[\[M3-S28\]\] Add test doubles for external services.

# M4 --- Authentication, users and sessions

## M4.1 --- User domain and persistence

-   [ ] \[\[M4-S01\]\] Define the Go User domain model.
-   [ ] \[\[M4-S02\]\] Map HTP ID as the participant identifier.
-   [ ] \[\[M4-S03\]\] Map name and optional email.
-   [ ] \[\[M4-S04\]\] Map college and department.
-   [ ] \[\[M4-S05\]\] Map profile-completion state.
-   [ ] \[\[M4-S06\]\] Map admin/staff/superuser distinctions
    separately.
-   [ ] \[\[M4-S07\]\] Implement user repository methods.
-   [ ] \[\[M4-S08\]\] Test user lookup by ID and HTP ID.
-   [ ] \[\[M4-S09\]\] Test unique HTP ID and email rules against source
    behavior.

## M4.2 --- Password and authentication compatibility

-   [ ] \[\[M4-S10\]\] Confirm Django production password hasher
    configuration.
-   [ ] \[\[M4-S11\]\] Build test vectors using non-production Django
    password hashes.
-   [ ] \[\[M4-S12\]\] Implement a verified legacy Django hash checker
    or approved bridge.
-   [ ] \[\[M4-S13\]\] Implement secure password hashing for new/rehash
    credentials.
-   [ ] \[\[M4-S14\]\] Test valid and invalid legacy password
    verification.
-   [ ] \[\[M4-S15\]\] Test transparent hash upgrade if selected.
-   [ ] \[\[M4-S16\]\] Implement the source token/session credential
    format.
-   [ ] \[\[M4-S17\]\] Implement credential validation middleware.
-   [ ] \[\[M4-S18\]\] Implement sign-in throttling.
-   [ ] \[\[M4-S19\]\] Test expired, revoked and malformed credentials.

## M4.3 --- HTP verification and signup

-   [ ] \[\[M4-S20\]\] Document HTP verification request and response
    schema.
-   [ ] \[\[M4-S21\]\] Implement HTP API client.
-   [ ] \[\[M4-S22\]\] Add HTP API timeout and error classification.
-   [ ] \[\[M4-S23\]\] Implement HTP ID validation.
-   [ ] \[\[M4-S24\]\] Implement signup service.
-   [ ] \[\[M4-S25\]\] Implement signup handler.
-   [ ] \[\[M4-S26\]\] Preserve signup/register route aliases.
-   [ ] \[\[M4-S27\]\] Test duplicate HTP ID.
-   [ ] \[\[M4-S28\]\] Test invalid HTP ID.
-   [ ] \[\[M4-S29\]\] Test HTP API unavailable behavior.
-   [ ] \[\[M4-S30\]\] Test signup response contract against Django.

## M4.4 --- Sign-in, sign-out and current user

-   [ ] \[\[M4-S31\]\] Implement sign-in service.
-   [ ] \[\[M4-S32\]\] Implement sign-in handler.
-   [ ] \[\[M4-S33\]\] Preserve signin/login route aliases.
-   [ ] \[\[M4-S34\]\] Implement login attempt persistence.
-   [ ] \[\[M4-S35\]\] Implement failed-login audit/security events.
-   [ ] \[\[M4-S36\]\] Implement sign-out/revocation behavior.
-   [ ] \[\[M4-S37\]\] Preserve signout/logout route aliases.
-   [ ] \[\[M4-S38\]\] Implement current-user endpoint.
-   [ ] \[\[M4-S39\]\] Test unauthenticated access.
-   [ ] \[\[M4-S40\]\] Test wrong password and unknown user behavior.
-   [ ] \[\[M4-S41\]\] Test successful sign-in and sign-out.
-   [ ] \[\[M4-S42\]\] Test token/session revocation.
-   [ ] \[\[M4-S43\]\] Test frontend credential compatibility.

## M4.5 --- Profile and account operations

-   [ ] \[\[M4-S44\]\] Implement complete-profile service and handler.
-   [ ] \[\[M4-S45\]\] Implement update-profile service and handler.
-   [ ] \[\[M4-S46\]\] Implement password-reset behavior from source.
-   [ ] \[\[M4-S47\]\] Implement heartbeat endpoint.
-   [ ] \[\[M4-S48\]\] Implement personal statistics endpoint.
-   [ ] \[\[M4-S49\]\] Implement profile-completion middleware.
-   [ ] \[\[M4-S50\]\] Test profile field validation.
-   [ ] \[\[M4-S51\]\] Test profile-completion access restrictions.
-   [ ] \[\[M4-S52\]\] Test password-reset authorization and abuse
    limits.

## M4.6 --- Session security and admin user operations

-   [ ] \[\[M4-S53\]\] Implement active user session repository.
-   [ ] \[\[M4-S54\]\] Implement single-active-session behavior if
    confirmed by source.
-   [ ] \[\[M4-S55\]\] Implement session activity updates.
-   [ ] \[\[M4-S56\]\] Implement session timeout.
-   [ ] \[\[M4-S57\]\] Implement session invalidation.
-   [ ] \[\[M4-S58\]\] Implement IP and user-agent tracking.
-   [ ] \[\[M4-S59\]\] Implement suspicious-login detection.
-   [ ] \[\[M4-S60\]\] Implement session security middleware.
-   [ ] \[\[M4-S61\]\] Implement admin dashboard data endpoint.
-   [ ] \[\[M4-S62\]\] Implement admin session listing.
-   [ ] \[\[M4-S63\]\] Implement admin login-attempt listing.
-   [ ] \[\[M4-S64\]\] Implement admin force-logout operation.
-   [ ] \[\[M4-S65\]\] Implement admin security-alert resolution.
-   [ ] \[\[M4-S66\]\] Implement expired-session cleanup operation.
-   [ ] \[\[M4-S67\]\] Test every admin operation with non-admin and
    admin users.
-   [ ] \[\[M4-S68\]\] Test session timeout and forced logout end to
    end.

# M5 --- Challenges

## M5.1 --- Challenge model and read operations

-   [ ] \[\[M5-S01\]\] Define Challenge domain model and DTOs.
-   [ ] \[\[M5-S02\]\] Implement challenge repository.
-   [ ] \[\[M5-S03\]\] Implement challenge list query.
-   [ ] \[\[M5-S04\]\] Implement challenge detail query.
-   [ ] \[\[M5-S05\]\] Preserve source ordering and pagination.
-   [ ] \[\[M5-S06\]\] Implement filtering/search/ordering supported by
    Django.
-   [ ] \[\[M5-S07\]\] Test released/hidden challenge visibility.
-   [ ] \[\[M5-S08\]\] Test challenge list/detail response contracts.

## M5.2 --- Challenge validation and admin CRUD

-   [ ] \[\[M5-S09\]\] Implement title and description validation.
-   [ ] \[\[M5-S10\]\] Implement HTML boilerplate persistence.
-   [ ] \[\[M5-S11\]\] Implement CSS boilerplate persistence.
-   [ ] \[\[M5-S12\]\] Implement palette `#RRGGBB` validation.
-   [ ] \[\[M5-S13\]\] Implement slug generation.
-   [ ] \[\[M5-S14\]\] Implement slug uniqueness under concurrent
    requests.
-   [ ] \[\[M5-S15\]\] Implement difficulty validation.
-   [ ] \[\[M5-S16\]\] Implement points behavior.
-   [ ] \[\[M5-S17\]\] Implement preview-image upload/storage.
-   [ ] \[\[M5-S18\]\] Implement ground-truth-image upload/storage.
-   [ ] \[\[M5-S19\]\] Implement create challenge handler.
-   [ ] \[\[M5-S20\]\] Implement update challenge handler.
-   [ ] \[\[M5-S21\]\] Implement delete challenge handler.
-   [ ] \[\[M5-S22\]\] Enforce exact admin permission behavior.
-   [ ] \[\[M5-S23\]\] Test CRUD validation and authorization.
-   [ ] \[\[M5-S24\]\] Test media URL compatibility.

## M5.3 --- Release and lock operations

-   [ ] \[\[M5-S25\]\] Implement challenge release operation.
-   [ ] \[\[M5-S26\]\] Implement challenge hide/unrelease operation if
    present in source.
-   [ ] \[\[M5-S27\]\] Implement challenge lock operation.
-   [ ] \[\[M5-S28\]\] Implement challenge unlock operation.
-   [ ] \[\[M5-S29\]\] Implement challenge release notifications.
-   [ ] \[\[M5-S30\]\] Implement challenge release audit events.
-   [ ] \[\[M5-S31\]\] Port slug-generation management command behavior.
-   [ ] \[\[M5-S32\]\] Port scheduled/manual release command behavior.
-   [ ] \[\[M5-S33\]\] Test challenge visibility and submission
    eligibility after state changes.

# M6 --- Teams

## M6.1 --- Team domain and repository

-   [ ] \[\[M6-S01\]\] Define Team domain model.
-   [ ] \[\[M6-S02\]\] Define ChallengeClaim domain model.
-   [ ] \[\[M6-S03\]\] Define TeamActivity domain model.
-   [ ] \[\[M6-S04\]\] Implement team repository.
-   [ ] \[\[M6-S05\]\] Implement challenge-claim repository.
-   [ ] \[\[M6-S06\]\] Implement team activity repository.
-   [ ] \[\[M6-S07\]\] Implement six-character invite-code generation.
-   [ ] \[\[M6-S08\]\] Handle invite-code collisions safely.
-   [ ] \[\[M6-S09\]\] Port team-name normalization.
-   [ ] \[\[M6-S10\]\] Port leetspeak/repeated-character normalization
    rules.
-   [ ] \[\[M6-S11\]\] Port team-name validation rules.
-   [ ] \[\[M6-S12\]\] Add unit tests for normalization and validation.

## M6.2 --- Team lifecycle

-   [ ] \[\[M6-S13\]\] Implement my-team query.
-   [ ] \[\[M6-S14\]\] Implement create-team transaction.
-   [ ] \[\[M6-S15\]\] Implement join-team transaction.
-   [ ] \[\[M6-S16\]\] Enforce two-member team limit.
-   [ ] \[\[M6-S17\]\] Enforce one-team-per-user rules as source
    requires.
-   [ ] \[\[M6-S18\]\] Implement leave-team behavior.
-   [ ] \[\[M6-S19\]\] Implement go-solo behavior.
-   [ ] \[\[M6-S20\]\] Implement team dashboard.
-   [ ] \[\[M6-S21\]\] Implement public team profile.
-   [ ] \[\[M6-S22\]\] Implement team activity timeline.
-   [ ] \[\[M6-S23\]\] Add audit events for team lifecycle actions.
-   [ ] \[\[M6-S24\]\] Add notifications for relevant team events.
-   [ ] \[\[M6-S25\]\] Test simultaneous invite-code joins.
-   [ ] \[\[M6-S26\]\] Test leave/join race conditions.
-   [ ] \[\[M6-S27\]\] Test ownership and team membership permissions.

## M6.3 --- Challenge claims

-   [ ] \[\[M6-S28\]\] Implement claim-challenge operation.
-   [ ] \[\[M6-S29\]\] Implement unclaim-challenge operation.
-   [ ] \[\[M6-S30\]\] Enforce one claim per team/challenge.
-   [ ] \[\[M6-S31\]\] Validate claimant is a team member.
-   [ ] \[\[M6-S32\]\] Record claim activity.
-   [ ] \[\[M6-S33\]\] Test simultaneous claims.
-   [ ] \[\[M6-S34\]\] Test claims after team membership changes.

# M7 --- Submission pipeline and renderer

## M7.1 --- Submission domain and API

-   [ ] \[\[M7-S01\]\] Define Submission domain model and DTOs.
-   [ ] \[\[M7-S02\]\] Implement submission repository.
-   [ ] \[\[M7-S03\]\] Implement submission code-length calculation.
-   [ ] \[\[M7-S04\]\] Implement HTML input size validation.
-   [ ] \[\[M7-S05\]\] Implement CSS input size validation.
-   [ ] \[\[M7-S06\]\] Port the exact source sanitizer policy.
-   [ ] \[\[M7-S07\]\] Add sanitizer test corpus for tags, attributes
    and CSS.
-   [ ] \[\[M7-S08\]\] Implement submission ownership checks.
-   [ ] \[\[M7-S09\]\] Implement submission create endpoint.
-   [ ] \[\[M7-S10\]\] Implement current-user submission list.
-   [ ] \[\[M7-S11\]\] Implement submission detail endpoint.
-   [ ] \[\[M7-S12\]\] Implement admin all-submissions endpoint.
-   [ ] \[\[M7-S13\]\] Implement admin submissions-by-challenge
    endpoint.
-   [ ] \[\[M7-S14\]\] Implement admin submissions-by-user endpoint.
-   [ ] \[\[M7-S15\]\] Preserve router-generated detail/list route
    behavior.
-   [ ] \[\[M7-S16\]\] Test submission API contract and permissions.

## M7.2 --- Competition eligibility and submission rules

-   [ ] \[\[M7-S17\]\] Port competition-window calculation.
-   [ ] \[\[M7-S18\]\] Port active/ended competition checks.
-   [ ] \[\[M7-S19\]\] Port paused competition checks.
-   [ ] \[\[M7-S20\]\] Port challenge release/lock eligibility checks.
-   [ ] \[\[M7-S21\]\] Port team submission rules.
-   [ ] \[\[M7-S22\]\] Port manual submission limit.
-   [ ] \[\[M7-S23\]\] Port auto-save submission behavior.
-   [ ] \[\[M7-S24\]\] Port submission count semantics.
-   [ ] \[\[M7-S25\]\] Enforce eligibility and creation atomically.
-   [ ] \[\[M7-S26\]\] Test competition boundary timestamps.
-   [ ] \[\[M7-S27\]\] Test repeated and concurrent submission attempts.

## M7.3 --- Queue and worker foundation

-   [ ] \[\[M7-S28\]\] Select and document the Go job queue
    implementation.
-   [ ] \[\[M7-S29\]\] Define job payload and versioning.
-   [ ] \[\[M7-S30\]\] Implement queue producer.
-   [ ] \[\[M7-S31\]\] Implement queue consumer.
-   [ ] \[\[M7-S32\]\] Implement worker concurrency limits.
-   [ ] \[\[M7-S33\]\] Implement job timeout and cancellation.
-   [ ] \[\[M7-S34\]\] Implement retry/backoff policy from source.
-   [ ] \[\[M7-S35\]\] Implement failed-job/dead-letter visibility.
-   [ ] \[\[M7-S36\]\] Implement duplicate-job protection.
-   [ ] \[\[M7-S37\]\] Implement worker health/readiness.
-   [ ] \[\[M7-S38\]\] Test worker restart and job recovery.

## M7.4 --- Browser rendering

-   [ ] \[\[M7-S39\]\] Audit the source renderer's HTML/CSS composition.
-   [ ] \[\[M7-S40\]\] Record exact browser viewport and screenshot
    settings.
-   [ ] \[\[M7-S41\]\] Record Playwright browser/runtime requirements.
-   [ ] \[\[M7-S42\]\] Decide embedded Go Playwright or isolated
    renderer service.
-   [ ] \[\[M7-S43\]\] Create renderer interface.
-   [ ] \[\[M7-S44\]\] Implement renderer request validation.
-   [ ] \[\[M7-S45\]\] Implement browser launch and lifecycle.
-   [ ] \[\[M7-S46\]\] Implement isolated page/context creation.
-   [ ] \[\[M7-S47\]\] Implement HTML/CSS composition with challenge
    boilerplate.
-   [ ] \[\[M7-S48\]\] Implement screenshot capture.
-   [ ] \[\[M7-S49\]\] Implement render timeout.
-   [ ] \[\[M7-S50\]\] Implement maximum output image size.
-   [ ] \[\[M7-S51\]\] Implement renderer cleanup on success and
    failure.
-   [ ] \[\[M7-S52\]\] Restrict renderer network access.
-   [ ] \[\[M7-S53\]\] Apply process/container CPU and memory limits.
-   [ ] \[\[M7-S54\]\] Store rendered PNG using compatible media
    paths/URLs.
-   [ ] \[\[M7-S55\]\] Test visual output against source renderer
    fixtures.
-   [ ] \[\[M7-S56\]\] Test timeout, crash and oversized screenshot
    behavior.

## M7.5 --- Heatmap scoring

-   [ ] \[\[M7-S57\]\] Document heatmap API request schema.
-   [ ] \[\[M7-S58\]\] Document heatmap API response schema.
-   [ ] \[\[M7-S59\]\] Implement heatmap HTTP client.
-   [ ] \[\[M7-S60\]\] Implement heatmap timeout.
-   [ ] \[\[M7-S61\]\] Implement heatmap error classification.
-   [ ] \[\[M7-S62\]\] Implement ground-truth image selection.
-   [ ] \[\[M7-S63\]\] Implement preview-image fallback.
-   [ ] \[\[M7-S64\]\] Implement similarity score parsing and precision.
-   [ ] \[\[M7-S65\]\] Implement difference-image handling if returned.
-   [ ] \[\[M7-S66\]\] Test valid, malformed, timeout and unavailable
    heatmap responses.

## M7.6 --- Submission job orchestration

-   [ ] \[\[M7-S67\]\] Implement queued-to-rendering transition.
-   [ ] \[\[M7-S68\]\] Implement rendering-to-scoring transition.
-   [ ] \[\[M7-S69\]\] Implement scoring-to-completed transition.
-   [ ] \[\[M7-S70\]\] Implement no-reference-image completion behavior.
-   [ ] \[\[M7-S71\]\] Implement retryable failure behavior.
-   [ ] \[\[M7-S72\]\] Implement permanent failure behavior.
-   [ ] \[\[M7-S73\]\] Persist error messages compatibly.
-   [ ] \[\[M7-S74\]\] Ensure status updates are transactionally
    consistent.
-   [ ] \[\[M7-S75\]\] Implement submission queued/scored/failed
    notifications.
-   [ ] \[\[M7-S76\]\] Implement submission audit events.
-   [ ] \[\[M7-S77\]\] Implement submission retry endpoint.
-   [ ] \[\[M7-S78\]\] Implement submission comparison endpoint.
-   [ ] \[\[M7-S79\]\] Implement submission extended detail endpoint.
-   [ ] \[\[M7-S80\]\] Port recovery command behavior.
-   [ ] \[\[M7-S81\]\] Port rejudge command behavior.
-   [ ] \[\[M7-S82\]\] Implement stuck-job detection and recovery.
-   [ ] \[\[M7-S83\]\] Test complete pipeline with renderer and heatmap
    test doubles.
-   [ ] \[\[M7-S84\]\] Test end-to-end pipeline with isolated real
    renderer.

# M8 --- Competition state and controls

-   [ ] \[\[M8-S01\]\] Define CompetitionState domain model.
-   [ ] \[\[M8-S02\]\] Implement singleton state retrieval/creation.
-   [ ] \[\[M8-S03\]\] Implement active state.
-   [ ] \[\[M8-S04\]\] Implement pause operation.
-   [ ] \[\[M8-S05\]\] Implement resume operation.
-   [ ] \[\[M8-S06\]\] Implement accumulated paused-duration
    calculation.
-   [ ] \[\[M8-S07\]\] Implement extension operation.
-   [ ] \[\[M8-S08\]\] Implement total extension calculation.
-   [ ] \[\[M8-S09\]\] Implement competition status endpoint.
-   [ ] \[\[M8-S10\]\] Implement admin pause endpoint.
-   [ ] \[\[M8-S11\]\] Implement admin resume endpoint.
-   [ ] \[\[M8-S12\]\] Implement admin extend endpoint.
-   [ ] \[\[M8-S13\]\] Implement competition-state cache only if
    required.
-   [ ] \[\[M8-S14\]\] Implement cache invalidation on state changes.
-   [ ] \[\[M8-S15\]\] Emit competition notifications.
-   [ ] \[\[M8-S16\]\] Emit competition audit events.
-   [ ] \[\[M8-S17\]\] Test pause/resume timing calculations.
-   [ ] \[\[M8-S18\]\] Test concurrent state changes.
-   [ ] \[\[M8-S19\]\] Implement submission system health endpoint.
-   [ ] \[\[M8-S20\]\] Test health/readiness dependency reporting.

# M9 --- Leaderboard

-   [ ] \[\[M9-S01\]\] Read and document `leaderboard/services.py`
    algorithm.
-   [ ] \[\[M9-S02\]\] Record participant/team score aggregation rules.
-   [ ] \[\[M9-S03\]\] Record eligibility filters.
-   [ ] \[\[M9-S04\]\] Record tie-breaking behavior.
-   [ ] \[\[M9-S05\]\] Record sorting and pagination behavior.
-   [ ] \[\[M9-S06\]\] Create fixed leaderboard fixtures from Django
    behavior.
-   [ ] \[\[M9-S07\]\] Implement leaderboard repository queries.
-   [ ] \[\[M9-S08\]\] Implement leaderboard calculation service.
-   [ ] \[\[M9-S09\]\] Implement leaderboard HTTP endpoint.
-   [ ] \[\[M9-S10\]\] Implement cache only if source behavior requires
    it.
-   [ ] \[\[M9-S11\]\] Test ties and edge cases.
-   [ ] \[\[M9-S12\]\] Compare Go output with Django for identical
    fixtures.
-   [ ] \[\[M9-S13\]\] Inspect query plans and optimize indexes.
-   [ ] \[\[M9-S14\]\] Verify leaderboard consistency with export
    results.

# M10 --- Practice module

## M10.1 --- Practice submissions

-   [ ] \[\[M10-S01\]\] Define PracticeSubmission model and DTOs.
-   [ ] \[\[M10-S02\]\] Implement practice submission repository.
-   [ ] \[\[M10-S03\]\] Implement practice status endpoint.
-   [ ] \[\[M10-S04\]\] Implement practice mode toggle.
-   [ ] \[\[M10-S05\]\] Implement practice submit endpoint.
-   [ ] \[\[M10-S06\]\] Reuse or isolate renderer according to source
    behavior.
-   [ ] \[\[M10-S07\]\] Reuse or isolate heatmap scoring according to
    source behavior.
-   [ ] \[\[M10-S08\]\] Implement unlimited practice attempt semantics.
-   [ ] \[\[M10-S09\]\] Implement practice history by challenge.
-   [ ] \[\[M10-S10\]\] Implement practice leaderboard.
-   [ ] \[\[M10-S11\]\] Ensure practice results do not contaminate
    competition ranking.
-   [ ] \[\[M10-S12\]\] Test practice/competition data separation.

## M10.2 --- Official solutions

-   [ ] \[\[M10-S13\]\] Define OfficialSolution model and DTOs.
-   [ ] \[\[M10-S14\]\] Implement official solution repository.
-   [ ] \[\[M10-S15\]\] Implement official solution retrieval.
-   [ ] \[\[M10-S16\]\] Enforce publication visibility rules.
-   [ ] \[\[M10-S17\]\] Implement publish-solution admin operation.
-   [ ] \[\[M10-S18\]\] Test unpublished and published solution
    behavior.
-   [ ] \[\[M10-S19\]\] Test admin authorization.

# M11 --- Announcements

-   [ ] \[\[M11-S01\]\] Define Announcement domain model.
-   [ ] \[\[M11-S02\]\] Define AnnouncementRead domain model.
-   [ ] \[\[M11-S03\]\] Implement announcement repository.
-   [ ] \[\[M11-S04\]\] Implement announcement list endpoint.
-   [ ] \[\[M11-S05\]\] Implement active/expiry filtering.
-   [ ] \[\[M11-S06\]\] Implement announcement type validation.
-   [ ] \[\[M11-S07\]\] Implement create announcement endpoint.
-   [ ] \[\[M11-S08\]\] Implement delete announcement endpoint.
-   [ ] \[\[M11-S09\]\] Implement pin announcement endpoint.
-   [ ] \[\[M11-S10\]\] Enforce one pinned announcement at a time
    transactionally.
-   [ ] \[\[M11-S11\]\] Implement mark-one-read endpoint.
-   [ ] \[\[M11-S12\]\] Implement mark-all-read endpoint.
-   [ ] \[\[M11-S13\]\] Implement per-user read tracking.
-   [ ] \[\[M11-S14\]\] Add announcement audit events.
-   [ ] \[\[M11-S15\]\] Add announcement notifications if source does
    so.
-   [ ] \[\[M11-S16\]\] Test expiry, pinning and read-state behavior.
-   [ ] \[\[M11-S17\]\] Test announcement admin permissions.

# M12 --- Notifications

-   [ ] \[\[M12-S01\]\] Define Notification domain model and
    notification type constants.
-   [ ] \[\[M12-S02\]\] Implement notification repository.
-   [ ] \[\[M12-S03\]\] Implement notification list endpoint.
-   [ ] \[\[M12-S04\]\] Implement mark-read endpoint.
-   [ ] \[\[M12-S05\]\] Implement delete endpoint.
-   [ ] \[\[M12-S06\]\] Enforce notification ownership.
-   [ ] \[\[M12-S07\]\] Implement submission lifecycle notification
    creation.
-   [ ] \[\[M12-S08\]\] Implement challenge release notification
    creation.
-   [ ] \[\[M12-S09\]\] Implement competition state notification
    creation.
-   [ ] \[\[M12-S10\]\] Implement announcement notification creation.
-   [ ] \[\[M12-S11\]\] Match source ordering and unread behavior.
-   [ ] \[\[M12-S12\]\] Test notification creation and ownership.
-   [ ] \[\[M12-S13\]\] Test duplicate event handling.

# M13 --- Audit logging

-   [ ] \[\[M13-S01\]\] Define AuditLog model and event type constants.
-   [ ] \[\[M13-S02\]\] Implement audit repository.
-   [ ] \[\[M13-S03\]\] Implement audit service.
-   [ ] \[\[M13-S04\]\] Capture actor/user context.
-   [ ] \[\[M13-S05\]\] Capture team and challenge context.
-   [ ] \[\[M13-S06\]\] Capture IP and user-agent safely.
-   [ ] \[\[M13-S07\]\] Capture before/after values where required.
-   [ ] \[\[M13-S08\]\] Add authentication audit events.
-   [ ] \[\[M13-S09\]\] Add team audit events.
-   [ ] \[\[M13-S10\]\] Add competition audit events.
-   [ ] \[\[M13-S11\]\] Add challenge audit events.
-   [ ] \[\[M13-S12\]\] Add submission audit events.
-   [ ] \[\[M13-S13\]\] Add leaderboard/admin audit events.
-   [ ] \[\[M13-S14\]\] Add security audit events.
-   [ ] \[\[M13-S15\]\] Implement admin audit listing endpoint.
-   [ ] \[\[M13-S16\]\] Implement source-compatible filters and
    ordering.
-   [ ] \[\[M13-S17\]\] Test that failed business transactions do not
    create misleading success audit events.

# M14 --- Security and abuse protection

## M14.1 --- Request protection

-   [ ] \[\[M14-S01\]\] Audit source bot-protection rules.
-   [ ] \[\[M14-S02\]\] Audit source API security detection rules.
-   [ ] \[\[M14-S03\]\] Audit request fingerprint rules.
-   [ ] \[\[M14-S04\]\] Implement trusted proxy/IP resolution.
-   [ ] \[\[M14-S05\]\] Implement request fingerprint extraction.
-   [ ] \[\[M14-S06\]\] Implement suspicious-pattern detection.
-   [ ] \[\[M14-S07\]\] Implement SQL-injection pattern detection.
-   [ ] \[\[M14-S08\]\] Implement path-traversal detection.
-   [ ] \[\[M14-S09\]\] Implement endpoint-enumeration detection.
-   [ ] \[\[M14-S10\]\] Implement automated-tool detection.
-   [ ] \[\[M14-S11\]\] Implement invalid-fingerprint detection.
-   [ ] \[\[M14-S12\]\] Implement request rate limiting.
-   [ ] \[\[M14-S13\]\] Implement login-specific rate limiting.
-   [ ] \[\[M14-S14\]\] Implement submission-specific rate limiting.
-   [ ] \[\[M14-S15\]\] Test false positives with normal frontend
    traffic.

## M14.2 --- Incidents, IP blocks and alerts

-   [ ] \[\[M14-S16\]\] Define SecurityIncident model.
-   [ ] \[\[M14-S17\]\] Define BlockedIP model.
-   [ ] \[\[M14-S18\]\] Define SecurityAlert model.
-   [ ] \[\[M14-S19\]\] Implement incident repository.
-   [ ] \[\[M14-S20\]\] Implement blocked-IP repository.
-   [ ] \[\[M14-S21\]\] Implement security alert repository.
-   [ ] \[\[M14-S22\]\] Implement incident persistence.
-   [ ] \[\[M14-S23\]\] Implement temporary IP block behavior.
-   [ ] \[\[M14-S24\]\] Implement permanent IP block behavior.
-   [ ] \[\[M14-S25\]\] Implement automatic block rules from source.
-   [ ] \[\[M14-S26\]\] Implement manual admin block/unblock operations
    if present.
-   [ ] \[\[M14-S27\]\] Implement email alert service.
-   [ ] \[\[M14-S28\]\] Implement WhatsApp alert integration if
    retained.
-   [ ] \[\[M14-S29\]\] Implement admin security dashboard.
-   [ ] \[\[M14-S30\]\] Implement alert resolution.
-   [ ] \[\[M14-S31\]\] Port daily security summary command.
-   [ ] \[\[M14-S32\]\] Test incident creation and block expiry.
-   [ ] \[\[M14-S33\]\] Test alert failure without breaking request
    processing.
-   [ ] \[\[M14-S34\]\] Test security middleware end to end.

# M15 --- Exports and reports

-   [ ] \[\[M15-S01\]\] Document exact leaderboard CSV columns and
    order.
-   [ ] \[\[M15-S02\]\] Implement leaderboard CSV export.
-   [ ] \[\[M15-S03\]\] Document exact teams CSV columns and order.
-   [ ] \[\[M15-S04\]\] Implement teams CSV export.
-   [ ] \[\[M15-S05\]\] Document exact participants CSV columns and
    order.
-   [ ] \[\[M15-S06\]\] Implement participants CSV export.
-   [ ] \[\[M15-S07\]\] Document exact submissions CSV columns and
    order.
-   [ ] \[\[M15-S08\]\] Implement submissions CSV export.
-   [ ] \[\[M15-S09\]\] Document exact challenge-score CSV columns and
    order.
-   [ ] \[\[M15-S10\]\] Implement challenge-score CSV export.
-   [ ] \[\[M15-S11\]\] Document final report sections and calculations.
-   [ ] \[\[M15-S12\]\] Implement final competition report.
-   [ ] \[\[M15-S13\]\] Match source filenames and content-disposition
    headers.
-   [ ] \[\[M15-S14\]\] Enforce export permissions.
-   [ ] \[\[M15-S15\]\] Test CSV escaping, Unicode and empty datasets.
-   [ ] \[\[M15-S16\]\] Compare export output with Django fixtures.

# M16 --- Admin functionality and management operations

-   [ ] \[\[M16-S01\]\] Inventory Django Jazzmin admin models and custom
    actions.
-   [ ] \[\[M16-S02\]\] Inventory user admin operations.
-   [ ] \[\[M16-S03\]\] Inventory challenge admin operations.
-   [ ] \[\[M16-S04\]\] Inventory submission admin operations.
-   [ ] \[\[M16-S05\]\] Inventory team admin operations.
-   [ ] \[\[M16-S06\]\] Inventory security admin operations.
-   [ ] \[\[M16-S07\]\] Decide which operations need Go admin API
    endpoints.
-   [ ] \[\[M16-S08\]\] Decide whether a separate admin frontend is
    required.
-   [ ] \[\[M16-S09\]\] Implement admin user-management operations.
-   [ ] \[\[M16-S10\]\] Implement admin challenge-management operations.
-   [ ] \[\[M16-S11\]\] Implement admin submission monitoring/rejudge
    operations.
-   [ ] \[\[M16-S12\]\] Implement admin team-management operations if
    required.
-   [ ] \[\[M16-S13\]\] Implement admin security operations.
-   [ ] \[\[M16-S14\]\] Implement admin export access.
-   [ ] \[\[M16-S15\]\] Test every admin operation with least-privilege
    checks.
-   [ ] \[\[M16-S16\]\] Document replacement workflows for Django Admin
    users.

# M17 --- Cross-module integration and compatibility

-   [ ] \[\[M17-S01\]\] Register all module routes in the root router.
-   [ ] \[\[M17-S02\]\] Verify every source route has a Go equivalent or
    approved deprecation.
-   [ ] \[\[M17-S03\]\] Verify every source HTTP method is preserved.
-   [ ] \[\[M17-S04\]\] Verify route aliases are preserved.
-   [ ] \[\[M17-S05\]\] Verify auth and permission behavior on all
    routes.
-   [ ] \[\[M17-S06\]\] Verify request DTO field names and types.
-   [ ] \[\[M17-S07\]\] Verify response field names and types.
-   [ ] \[\[M17-S08\]\] Verify null/empty/omitted field behavior.
-   [ ] \[\[M17-S09\]\] Verify timestamps and timezone handling.
-   [ ] \[\[M17-S10\]\] Verify decimal score precision.
-   [ ] \[\[M17-S11\]\] Verify pagination format and defaults.
-   [ ] \[\[M17-S12\]\] Verify filtering/search/ordering behavior.
-   [ ] \[\[M17-S13\]\] Verify error response format and status codes.
-   [ ] \[\[M17-S14\]\] Verify CORS behavior with the actual React
    frontend.
-   [ ] \[\[M17-S15\]\] Verify media URL behavior with the actual React
    frontend.
-   [ ] \[\[M17-S16\]\] Verify notification and audit side effects.
-   [ ] \[\[M17-S17\]\] Verify all background jobs and scheduled
    operations.
-   [ ] \[\[M17-S18\]\] Run Django-vs-Go contract tests for
    authentication.
-   [ ] \[\[M17-S19\]\] Run Django-vs-Go contract tests for challenges.
-   [ ] \[\[M17-S20\]\] Run Django-vs-Go contract tests for submissions.
-   [ ] \[\[M17-S21\]\] Run Django-vs-Go contract tests for teams.
-   [ ] \[\[M17-S22\]\] Run Django-vs-Go contract tests for leaderboard
    and practice.
-   [ ] \[\[M17-S23\]\] Run Django-vs-Go contract tests for
    announcements and notifications.
-   [ ] \[\[M17-S24\]\] Run Django-vs-Go contract tests for audit,
    security and exports.
-   [ ] \[\[M17-S25\]\] Fix all unexplained compatibility differences.

# M18 --- Security review and hardening

-   [ ] \[\[M18-S01\]\] Review authentication and session lifecycle.
-   [ ] \[\[M18-S02\]\] Review password migration and hash upgrade
    behavior.
-   [ ] \[\[M18-S03\]\] Review authorization and object ownership
    checks.
-   [ ] \[\[M18-S04\]\] Review SQL query parameterization.
-   [ ] \[\[M18-S05\]\] Review request validation and body limits.
-   [ ] \[\[M18-S06\]\] Review HTML/CSS sanitization policy.
-   [ ] \[\[M18-S07\]\] Review renderer sandbox and network isolation.
-   [ ] \[\[M18-S08\]\] Review media upload and path handling.
-   [ ] \[\[M18-S09\]\] Review CORS and trusted proxy configuration.
-   [ ] \[\[M18-S10\]\] Review rate limits and abuse controls.
-   [ ] \[\[M18-S11\]\] Review secrets handling and log redaction.
-   [ ] \[\[M18-S12\]\] Review admin and export authorization.
-   [ ] \[\[M18-S13\]\] Run dependency vulnerability checks.
-   [ ] \[\[M18-S14\]\] Run static analysis and race detector.
-   [ ] \[\[M18-S15\]\] Fix all critical/high findings before
    deployment.

# M19 --- Observability, performance and resilience

-   [ ] \[\[M19-S01\]\] Add request latency and status metrics.
-   [ ] \[\[M19-S02\]\] Add database pool metrics.
-   [ ] \[\[M19-S03\]\] Add queue depth and worker metrics.
-   [ ] \[\[M19-S04\]\] Add render duration/failure metrics.
-   [ ] \[\[M19-S05\]\] Add heatmap request duration/failure metrics.
-   [ ] \[\[M19-S06\]\] Add structured correlation IDs across API and
    worker jobs.
-   [ ] \[\[M19-S07\]\] Add operational dashboards or documented metric
    queries.
-   [ ] \[\[M19-S08\]\] Inspect slow database queries.
-   [ ] \[\[M19-S09\]\] Add/adjust indexes based on query plans.
-   [ ] \[\[M19-S10\]\] Load-test authentication endpoints.
-   [ ] \[\[M19-S11\]\] Load-test challenge and leaderboard reads.
-   [ ] \[\[M19-S12\]\] Load-test submission enqueue throughput.
-   [ ] \[\[M19-S13\]\] Load-test worker rendering concurrency.
-   [ ] \[\[M19-S14\]\] Test PostgreSQL outage behavior.
-   [ ] \[\[M19-S15\]\] Test Redis/queue outage behavior.
-   [ ] \[\[M19-S16\]\] Test heatmap outage behavior.
-   [ ] \[\[M19-S17\]\] Test renderer crash and timeout recovery.
-   [ ] \[\[M19-S18\]\] Run a realistic concurrent-user test.
-   [ ] \[\[M19-S19\]\] Record hardware, dataset, traffic profile and
    test results.
-   [ ] \[\[M19-S20\]\] Set capacity claims only from measured results.

# M20 --- Packaging and deployment

## M20.1 --- Containers and reverse proxy

-   [ ] \[\[M20-S01\]\] Create production Dockerfile for API.
-   [ ] \[\[M20-S02\]\] Create production Dockerfile/target for worker.
-   [ ] \[\[M20-S03\]\] Add migration container/command.
-   [ ] \[\[M20-S04\]\] Create Compose configuration for local
    development.
-   [ ] \[\[M20-S05\]\] Configure PostgreSQL service and persistent
    volume.
-   [ ] \[\[M20-S06\]\] Configure Redis service if selected.
-   [ ] \[\[M20-S07\]\] Configure media volume or object storage.
-   [ ] \[\[M20-S08\]\] Configure isolated renderer runtime.
-   [ ] \[\[M20-S09\]\] Port and review Nginx reverse-proxy rules.
-   [ ] \[\[M20-S10\]\] Configure TLS termination and security headers.
-   [ ] \[\[M20-S11\]\] Verify health checks and dependency startup
    ordering.

## M20.2 --- Production operations

-   [ ] \[\[M20-S12\]\] Document production environment variables.
-   [ ] \[\[M20-S13\]\] Document secret provisioning.
-   [ ] \[\[M20-S14\]\] Document database backup schedule.
-   [ ] \[\[M20-S15\]\] Document restore procedure.
-   [ ] \[\[M20-S16\]\] Document media backup/restore.
-   [ ] \[\[M20-S17\]\] Document log rotation and retention.
-   [ ] \[\[M20-S18\]\] Document worker restart and failed-job recovery.
-   [ ] \[\[M20-S19\]\] Document database migration procedure.
-   [ ] \[\[M20-S20\]\] Document rollback procedure.
-   [ ] \[\[M20-S21\]\] Test deployment in staging.
-   [ ] \[\[M20-S22\]\] Test staging smoke tests.
-   [ ] \[\[M20-S23\]\] Test staging rollback to Django.

# M21 --- Staged cutover and Django retirement

-   [ ] \[\[M21-S01\]\] Freeze and back up the source database before
    cutover rehearsal.
-   [ ] \[\[M21-S02\]\] Deploy Go API and worker to staging.
-   [ ] \[\[M21-S03\]\] Restore a production-like database copy into
    staging.
-   [ ] \[\[M21-S04\]\] Verify user login with existing accounts.
-   [ ] \[\[M21-S05\]\] Verify all existing media URLs and files.
-   [ ] \[\[M21-S06\]\] Verify challenge visibility and release state.
-   [ ] \[\[M21-S07\]\] Verify team membership and claims.
-   [ ] \[\[M21-S08\]\] Verify submission history and processing.
-   [ ] \[\[M21-S09\]\] Verify leaderboard results.
-   [ ] \[\[M21-S10\]\] Verify practice history and official solutions.
-   [ ] \[\[M21-S11\]\] Verify announcements and notifications.
-   [ ] \[\[M21-S12\]\] Verify audit and security history.
-   [ ] \[\[M21-S13\]\] Verify all exports and admin workflows.
-   [ ] \[\[M21-S14\]\] Run full contract and regression suite.
-   [ ] \[\[M21-S15\]\] Run staging load and resilience tests.
-   [ ] \[\[M21-S16\]\] Approve production cutover plan.
-   [ ] \[\[M21-S17\]\] Take final database and media backups.
-   [ ] \[\[M21-S18\]\] Execute controlled traffic switch to Go.
-   [ ] \[\[M21-S19\]\] Monitor errors, latency, queue depth and user
    reports.
-   [ ] \[\[M21-S20\]\] Roll back if agreed failure thresholds are
    crossed.
-   [ ] \[\[M21-S21\]\] Confirm stable operation for the agreed
    observation window.
-   [ ] \[\[M21-S22\]\] Retire Django API and Celery only after all
    workflows are verified.
-   [ ] \[\[M21-S23\]\] Archive source deployment configuration and
    migration evidence.
-   [ ] \[\[M21-S24\]\] Publish final operations and maintenance
    documentation.

------------------------------------------------------------------------

## Definition of done

A module is complete only when:

-   [ ] Its source behavior has been documented.
-   [ ] Its Go implementation is complete.
-   [ ] Its database operations and constraints are tested.
-   [ ] Its authentication and authorization behavior is tested.
-   [ ] Its API contract matches the source or has an approved
    deviation.
-   [ ] Its error paths and concurrency behavior are tested.
-   [ ] Its side effects (jobs, notifications, audit events, media) are
    verified.
-   [ ] Its logs and operational behavior are documented.
-   [ ] Its code is formatted, linted, tested and committed.

## Current progress

-   [ ] M0 --- Source audit and migration specification
-   [ ] M1 --- Go repository and engineering foundation
-   [ ] M2 --- Database foundation and schema
-   [ ] M3 --- HTTP platform and shared services
-   [ ] M4 --- Authentication, users and sessions
-   [ ] M5 --- Challenges
-   [ ] M6 --- Teams
-   [ ] M7 --- Submission pipeline and renderer
-   [ ] M8 --- Competition state and controls
-   [ ] M9 --- Leaderboard
-   [ ] M10 --- Practice
-   [ ] M11 --- Announcements
-   [ ] M12 --- Notifications
-   [ ] M13 --- Audit logging
-   [ ] M14 --- Security and abuse protection
-   [ ] M15 --- Exports and reports
-   [ ] M16 --- Admin functionality
-   [ ] M17 --- Cross-module integration
-   [ ] M18 --- Security hardening
-   [ ] M19 --- Observability and performance
-   [ ] M20 --- Packaging and deployment
-   [ ] M21 --- Cutover and Django retirement
