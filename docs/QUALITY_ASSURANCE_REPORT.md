# QueueSense Quality Assurance Report

**Run date:** 3 December 2026
**Scope:** Local repository checks using synthetic data and the project-local PostgreSQL 17 cluster. No production or hosted service was accessed.

## Summary

| Check | Result |
| --- | --- |
| Backend API and service tests | **150 passed**, 2 dependency deprecation warnings |
| Database migrations and integrity (PGlite) | **Passed** across all 18 migrations; row preservation, seed/KPI parity, constraints and rollback verified |
| Synthetic data generator | **7 passed** |
| Frontend TypeScript | **Passed** |
| Frontend production build | **Passed** |
| Frontend ESLint | **Passed** with 13 warnings and 0 errors |
| Playwright/browser journeys | **Not run**; no dedicated synthetic browser fixture and running app services were prepared |
| Docker/Compose, hosted CI, external integrations | **Not run** |

No application bug was confirmed during the checks that ran, so no code fix was made. The backend suite initially could not connect because the project-local database was stopped and the sandbox blocked loopback access. After starting the existing project-local cluster and using the documented temporary-schema fixture, the full backend suite passed. The initial setup errors were environmental and are not counted as application test failures.

## Tests executed

### Backend and API

Ran the complete `backend/tests` pytest suite against PostgreSQL 17. Its fixture creates a unique `test_auth_*` schema, applies the migrations inside it, and removes that schema at teardown. It does not truncate or migrate the application schema.

Coverage includes login/session lifecycle, password and role checks, JWT validation and refresh/logout, authorization and record ownership, queue check-in and transitions, concurrent token/appointment operations, patient identity, analytics/reports, predictions and fallbacks, input/security hardening, traffic budgets, database timeouts, health/error handling and partner aggregate privacy.

**Result:** 150 passed; 2 upstream deprecation warnings from Starlette/httpx/AnyIO. No failing tests.

This is broad API/service coverage, but it is not a separately generated request against every documented route and every possible payload.

### Database

- `npm test --prefix database` ran migrations 001–018 in an in-memory PGlite PostgreSQL instance.
- Verified existing row preservation through identity migrations, synthetic seed counts, department KPI parity, integrity constraints and transaction rollback.
- The pytest fixture separately exercised the migrations and database-backed application behavior against native PostgreSQL in its temporary schema.

**Result:** Passed. The PostgreSQL cluster used was the project-local cluster on loopback port 55432; no production database was used.

### Frontend and synthetic data

- `npm run lint --prefix frontend`: passed with 13 existing warnings and no errors. Warnings are in account-settings, arrivals, delivery-settings, patient-language, portal, sign-out, token-tools, welcome and workspace-preferences. They concern navigation style, image elements, hook dependencies and unused values.
- `npm run typecheck --prefix frontend`: passed.
- `npm run build --prefix frontend`: passed; Next.js compiled and generated all 8 static pages.
- `.venv/bin/python -m unittest discover -s data/generator -p 'test_*.py' -v`: 7 passed, covering bounds, FIFO/lunch behavior, references/tokens, reproducibility, schedule fit, event timestamps and summary parity.

## Security and access-control findings

- Automated backend coverage passed for persisted role checks, protected routes, record ownership, invalid/expired JWTs, session revocation, parameterized search and validation, SQL-like search characters, rate limits, safe error responses and privacy-filtered outputs.
- PGlite integrity checks passed for database constraints and rollback. Native PostgreSQL tests ran against the temporary schema.
- The repository’s earlier [security audit](SECURITY_AUDIT.md) documents remaining deployment risks, including patient-link lifetime/revocation policy, distributed client rate limiting, production ingress/CSP review, hosted gateway verification, secret rotation and operational recovery drills. Those deployment controls were not re-tested in this run.
- No passwords, tokens or local database credentials were added to this report or test output.

## Bugs found and fixes

- **Confirmed application bugs:** None in the checks executed.
- **Fixes made:** None.
- **Outstanding automated-test warnings:** 13 ESLint warnings and 2 dependency deprecation warnings, listed above. They did not fail their commands.

## Not tested in this run

- Playwright pages, browser console errors, visual layouts, navigation/form behavior and end-to-end reception → doctor → patient completion. The repository has Playwright scenarios, but this run did not provision their dedicated `queuesense_test` database/schema and start the API/frontend against it.
- Docker/Compose outage smoke tests, hosted CI, live Choreo/API gateway, external email/SMS/push providers, real clinic data, production ingress/CORS behavior, backup/restore, or a production dependency vulnerability rescan.
- A separate systematic fuzzing or penetration test across every endpoint and payload.

## Commands used

```sh
# Backend; TEST_DATABASE_URL was supplied in-process from the project-local
# owner configuration and was not printed. The pytest fixture creates/drops
# its uniquely named temporary schema.
.venv/bin/python -c "import os,subprocess; from backend.local_run import configure; os.environ['TEST_DATABASE_URL']=configure(owner=True); raise SystemExit(subprocess.call(['.venv/bin/python','-m','pytest','backend/tests','-q','--tb=short']))"

npm test --prefix database
.venv/bin/python -m unittest discover -s data/generator -p 'test_*.py' -v
npm run lint --prefix frontend
npm run typecheck --prefix frontend
npm run build --prefix frontend
```

## Readiness assessment

**Local automated readiness: good for the tested scope.** Backend, database migration/integrity, generator, frontend typecheck and production build checks passed. ESLint completed with warnings. This is not a full browser or deployment sign-off because browser journeys and hosted/production controls were not exercised.

## Manual verification recommended

1. Provision the documented dedicated synthetic browser test database, start the API and frontend on isolated ports, then run the Playwright suite. Review browser console output and the reception, doctor, manager and patient journeys.
2. Confirm production environment variables, secret-manager configuration, HTTPS origins, CORS/CSRF behavior, patient-link lifetime policy, proxy limits and gateway access rules in the intended deployment.
3. Run the documented Compose fault smoke and backup/restore rehearsal in a disposable environment, then verify external notification providers separately if enabled.
