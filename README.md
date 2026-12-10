## Description

This repository houses the reports API for all Topcoder and Topgear reports on the Topcoder platform.  The reports are pulled directly from live data, not a data warehouse, so they should be up-to-date when they are generated and the response is returned.

Reports return JSON data by default. Endpoints that support CSV can also return
CSV when the request sets `Accept: text/csv` (including the Challenges,
Topcoder, Member, and Admin report groups).

## Leaderboard handle colors

The generic (`/v6/reports/topcoder/leaderboard/generic`) and Marathon Match
(`/v6/reports/topcoder/leaderboard/mm`) reports return `ratingColor: "#555555"`
for members with a rating below 900, overriding any stored legacy gray color.
Ratings of 900 or higher and missing or nonnumeric ratings retain the stored
color. Website leaderboards use this response field to style member handles.

## Reports Portal Dashboards

The Reports Portal dashboard API is available under
`/v6/reports/dashboard`:

- `GET /v6/reports/dashboard` returns all dashboards, keyed as
  `newSignups`, `membersPaid`, `challengeParticipation`,
  `memberPaymentByMonth`, `memberPaymentByCustomer`, and `activeMembers`.
- `GET /v6/reports/dashboard/:dashboard` returns one dashboard. Supported
  slugs are `new-signups`, `members-paid`, `challenge-participation`,
  `member-payment-by-month`, `member-payment-by-customer`, and `active-members`.
- `GET /v6/reports/dashboard/export` downloads all monthly dashboard rows as
  a flat CSV.
- `GET /v6/reports/dashboard/:dashboard/export` downloads one dashboard as a
  flat CSV.

All endpoints accept optional ISO-8601 `startDate` (inclusive) and `endDate`
(exclusive) query parameters. With neither bound, the monthly series covers
the latest six UTC calendar months, including the current month. With one
bound, the other is derived six calendar months away. The response always
includes the resolved timestamps and zero-filled calendar months. The signup,
members-paid, and challenge-participation dashboards also include an all-time
summary.

Dashboard figures use these shared definitions:

- Signups come from `identity.user.create_date`. `status = 'A'` is activated;
  every other current status is not activated.
- Paid-member activity uses the latest non-cancelled finance payment for a
  `PAYMENT` winning. It is grouped by the payment creation month so projected
  payments that are owed or on hold remain visible. Members are deduplicated
  within each payment bucket and month.
- Member-payment values use the latest non-cancelled finance payment and group
  `gross_amount` by payment creation month, falling back to `total_amount`.
  The payment-by-customer dashboard uses the billing account's
  `subcontractingEndCustomer` (`reportingAccountName`) as the customer label,
  except TaaS payments for `Wipro Limited (NA subcontracting)` use `TaaS` and
  non-TaaS payments for `Topcoder` use `Topcoder`. The payment billing account
  takes precedence over the challenge billing account, including when its
  reporting account name is blank. The dashboard ranks the top five client/label
  pairs across the selected range, with distinct stable series keys for different
  labels under the same client. Unnamed or remaining customers are grouped under
  `Other Customers`.
- Challenge participation uses the latest actual phase completion month for
  Challenge, Marathon Match, and First2Finish cohorts. Registrants are
  Submitter resources, and submitters have a non-deleted submission for the
  same challenge and member. Each category is deduplicated by member and
  cohort month.
- Active members are the union of members with a paid payment (all categories),
  a Submitter/Registrant challenge registration, an engagement application, or
  a recorded engagement acceptance in the selected UTC month. Each member is
  counted once per month and once in the selected-range summary. Detail includes
  every qualifying activity, newest first; empty months have zero counts.
  Payments follow Recent Member Data: latest version, `PAID` status, `PAYMENT`
  winning type, and `date_paid` falling back to `created_at`. Registrations use
  `Resource.createdAt`; applications use `EngagementApplication.createdAt`,
  regardless of later status or engagement visibility. Acceptances use the
  immutable `EngagementAssignment.acceptedAt`, including ended assignments.
  Deploy the engagements acceptance-date migration/service for new acceptance
  events. Legacy acceptances with unknown dates are omitted; application and
  payment activity still qualify. The query tolerates the pre-migration schema.
  `ENGAGEMENTS_DB_URL` is required, as for the Engagement Data report. CSV exports
  include monthly unique counts and individual dated member activities.
  Activity on challenges and engagements in the projects listed in
  `REPORTS_ACTIVE_MEMBERS_EXCLUDED_PROJECT_IDS` (test projects) is omitted,
  including payments for those challenges and engagement assignments.
- Rates are percentages from 0 through 100.

Human access is limited to Administrator and Talent Manager roles. Machine
tokens require the `reports:all` scope.

The customer-payment SQL regression tests use an empty, disposable PostgreSQL
database and roll back all fixtures. After `nvm use`, run:

```sh
DASHBOARD_TEST_DATABASE_URL=postgresql://localhost/reports_test pnpm test --runInBand member-payment-by-customer.integration.spec.ts
```

## Salesforce Sales report

The read-only Sales UI and machine-only WIN sales integration dynamically run a
saved Salesforce report. See [SALES.md](SALES.md) for the two endpoints, dedicated
`reports:sales` scope, server credentials, response schema, refresh behavior,
and Salesforce completeness limits.

## Security

Report endpoints enforce their documented roles and scopes. Machine clients require the scopes granted to their client ID. The Sales UI endpoint is limited to Administrator/Talent Manager users, while the WIN Sales endpoint requires an M2M token with `reports:sales`.

The report directory (list of endpoints and parameters) is available at `GET /v6/reports/directory` and uses the same authorization rules as other endpoints. The service accepts bearer tokens from the standard `Authorization` header, and also from proxies that forward the token in `X-Authorization`/`X-Forwarded-Authorization`.

## Layout

Each report will be a separate SQL query, potentially with a few parameters (like a start and an end date, for example).  The individual SQL queries can be found in the `sql` folder and should be able to be run against the `topcoder-services` RDS database in dev or prod, with minimal changes to replace the parameters.

## Technology Stack

- **Framework**: NestJS
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Package Manager**: pnpm 11.15.1

## Prerequisites

- Node.js 26.13.1 (run `nvm use` to select the repository version)
- pnpm 11.15.1

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd reports-api-v6
```

### 2. Install Dependencies

This project uses pnpm as the package manager. Ensure you have it installed, then run:

```bash
pnpm install
```
### 4. Configure Environment Variables

Create a `.env` file in the root of the project. You can copy the example structure below. The default values are configured to work with the local Docker setup.

```bash
# .env

# PostgreSQL Database URL for Prisma
# This is used by Prisma to connect to your local PostgreSQL instance.
DATABASE_URL="postgresql://user:password@localhost:5432/lookups?schema=public"

# Engagements database used by Engagement Data and Active Members dashboards.
ENGAGEMENTS_DB_URL="postgresql://user:password@localhost:5432/engagements"

# The same report also reads member/profile/project data from the main
# DATABASE_URL connection, including members.member, members.memberAddress,
# members.memberPhone, identity.country, lookups.Country, and projects.projects.

# ---------------------------------------------------
# General statistics exclusions
# ---------------------------------------------------

# Challenge type names excluded from the general statistics win counts.
# JSON array or comma-separated. Defaults to '["Task","First2Finish"]'.
REPORTS_EXCLUDED_CHALLENGE_TYPES='["Task","First2Finish"]'

# Member user IDs excluded from the general statistics (country member details
# and top winners by country) and the expert skills statistics. JSON array or
# comma-separated; defaults to empty. The expert skills statistics always
# exclude tcwebservice (22838965), even if it is not listed here.
REPORTS_EXCLUDED_USER_IDS='["8547899","251280"]'

# Project IDs (test projects) whose challenge registrations, engagement
# applications/acceptances, and payments are omitted from the Active Members
# dashboard. JSON array or comma-separated. Defaults to
# '["1001120","34654","1001194"]'; set to '[]' to include every project.
REPORTS_ACTIVE_MEMBERS_EXCLUDED_PROJECT_IDS='["1001120","34654","1001194"]'

# Old tc-payments database URL (used by member-tax CSV export script)
OLD_PAYMENTS_DATABASE_URL="postgresql://user:password@localhost:5432/tc_payments?schema=public"

# ---------------------------------------------------
# JWT Authentication Secrets
# These are used by tc-core-library-js for validating JWTs.
# ---------------------------------------------------

# The secret key used to sign and verify JWTs.
AUTH_SECRET="mysecret"

# A JSON array string of valid token issuers.
VALID_ISSUERS='["https://topcoder-dev.auth0.com/","https://auth.topcoder-dev.com/","https://topcoder.auth0.com/","https://auth.topcoder.com/","https://api.topcoder.com","https://api.topcoder-dev.com"]'

## Running the Application

### Development Mode

To run the application in development mode with hot-reloading:

```bash
pnpm run dev
```

The application will be available at http://localhost:3000.

## Member Tax CSV Export

`member-tax` is generated as an offline CSV export (not an API endpoint).
The export enriches tax-form name/withholding values and payment-method names from the old payments database.

```bash
pnpm run export:member-tax -- --output ./member-tax.csv
```

Optional date window:

```bash
pnpm run export:member-tax -- --start-date 2025-01-01 --end-date 2026-01-01 --output ./member-tax-2025.csv
```

## Member Tax Aggregated CSV Export

Aggregated member-payment export (main database only):

```bash
pnpm run export:member-tax-aggregated -- --output ./member-tax-aggregated.csv
```

Optional date window:

```bash
pnpm run export:member-tax-aggregated -- --start-date 2025-01-01 --end-date 2026-01-01 --output ./member-tax-aggregated-2025.csv
```

## Public Statistics Endpoints

The following read-only endpoints are available without authentication to support the Community Statistics page. 

- `GET /v6/reports/statistics/srm/top-rated` — Highest rated SRM data (static JSON)
- `GET /v6/reports/statistics/srm/country-ratings` — SRM country ratings (static JSON)
- `GET /v6/reports/statistics/srm/competitions-count` — SRM number of competitions (static JSON)
- `GET /v6/reports/statistics/mm/top-rated` — Highest rated Marathon Match data (static JSON)
- `GET /v6/reports/statistics/mm/country-ratings` — Marathon Match country ratings (static JSON)
- `GET /v6/reports/statistics/mm/top-10-finishes` — Marathon Match Top 10 finishes (static JSON)
- `GET /v6/reports/statistics/mm/competitions-count` — Marathon Match number of competitions (static JSON)

Static datasets are stored under `data/statistics/srm` and `data/statistics/mm` and are packaged into the ECS image in the Dockerfile.

## Container Runtime

The production image uses Alpine 3.24's dynamically linked Node.js package,
constrained to the builder's Node major version (26 by default). The builder
remains pinned to `NODE_VERSION=26.5.1`; the runtime accepts available minor/patch
releases and package revisions within that major because Alpine replaces older
revisions. The image upgrades Alpine packages during the build so system security
fixes, including OpenSSL updates, are applied. The runtime runs as the unprivileged
`app` account (UID 10001) and intentionally excludes npm and pnpm; package
installation and application compilation happen only in builder stages.

## WIN showcase integration

See [WIN showcase export](./WIN.md) for `GET /v6/reports/WIN`, its `reports:win`
scope and role checks, payload fields, pagination, and database requirements.

## Shared authentication and bus client (v6 refresh)

This branch uses `tc-core-library-js` **4.0.0-rc.1**. Use its named
`createJwtVerifier` / `createJwtAuthenticator`, `createM2MClient`, and
`createBusApiClient` exports for shared authentication and bus API publishing.
Service-specific roles, scopes, sessions and ownership checks remain in this service.
The former bus wrapper dependency and local JWT cryptography must not be reintroduced.

RSA verification requires an exact configured issuer and audience (`JWT_AUDIENCE`
for client tokens, `AUTH0_AUDIENCE` for machine/API tokens, or this service's explicit
issuer-policy settings). HMAC secrets must be at least 32 bytes; no default secret
is supplied. Expiry is enforced. Machine identity comes from the shared verifier,
not the presence of scopes. Supply real development credentials through the service's
existing environment configuration before deployment.

Bus publishers use `createBusApiClient(config).postEvent(event)` with the existing
event envelope and optional key. Configure `BUSAPI_URL` for v6 and the existing
OAuth credentials/token provider. The client uses bounded HTTPS requests and does
not retry POSTs automatically. Application retry/outbox behavior remains local.

See the [core migration guide](https://github.com/topcoder-platform/tc-core-library-js/blob/v4.0.0-rc.1/MIGRATION.md)
for the API mapping, compatibility requirements, and rollout scope.

## Production technical and security runbook

[Service overview and runbook contents](docs/runbook-01-service-overview.md)
