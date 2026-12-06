# QueueSense Local Verification Report

**Run date:** 3 December 2026
**Environment:** Local Mac environment; synthetic clinic data only.

## Results

| Area | Result |
| --- | --- |
| PostgreSQL | Local PostgreSQL 17 cluster running on `127.0.0.1:55432` |
| Isolated browser database | `queuesense_test` created; fresh `test_browser_verify` schema migrated through 018 and loaded with synthetic data |
| API | `http://127.0.0.1:8001/health` returned HTTP 200 and `{"status":"ok"}` |
| Frontend | `http://127.0.0.1:3001/` returned HTTP 200 |
| Playwright | **8 passed, 0 failed, 0 skipped**; all configured Chromium scenarios ran |
| Browser console / HTTP errors | 0 console errors, 0 page errors and 0 HTTP 5xx responses across login and four role dashboards |
| Python packages | `.venv` is Python 3.12.14; `pip check` reported no broken requirements |
| Node packages | Frontend `node_modules` present; Playwright 1.63 Chromium revision 1243 installed |

The app processes and local database were listening on ports **3001**, **8001**, and **55432**, all bound to loopback. They are left running so the local app is ready to open. The final API run uses `queuesense_test.test_browser_verify`.

## Configuration inspected

- Frontend: Next.js 16.4.6. The package defaults to port 3001; the frontend server uses `AUTH_API_URL`, defaulting to `http://127.0.0.1:8001`.
- Backend: FastAPI/Uvicorn. The local launcher defaults to host `127.0.0.1`, API port 8001, and `FRONTEND_ORIGINS` containing localhost and loopback port 3001.
- Native PostgreSQL: the project-local PostgreSQL 17 cluster configuration specifies port 55432. The application credentials are stored in ignored `.local/database.json`; their values were not printed or copied into this report.
- Environment files: no root or app `.env` files were present. They are not needed for the current local setup because the native launcher reads its database configuration from `.local/database.json`. The browser run supplied its environment in-process and kept the temporary JWT signing value out of logs.
- Docker Compose: installed and inspected. Its default database host port is 5432, API 8001 and frontend 3001. Compose was not used because the existing native cluster is configured for 55432 and the run needed a separate synthetic database.
- Existing `scripts/start_local.py` calls local setup/bootstrap against the regular `queuesense` database, so it was not used. The API and frontend were started directly with `queuesense_test` selected.

## Synthetic database preparation

Created a new `queuesense_test` database and a clean `test_browser_verify` schema in that database. Applied migrations 001–018, loaded `data/generated/seed.sql`, created the four local demo roles with generated random password hashes, and applied the runtime grants and model registry setup. The backend connected using the restricted `queuesense_auth` role.

The four demo roles are accessed through the login page’s **Explore the demo** flow while `ENABLE_DEMO_LOGIN=true` is active locally. Their random passwords are intentionally not disclosed. No production patient records or real credentials were used.

## Browser scenarios executed

The existing `npm run test:browser --prefix frontend` suite ran all eight configured scenarios against the isolated database and the running app:

1. Admin views, check-in, queue lifecycle, reports, CSV validation and responsive layouts.
2. Appointment slots and anonymous arrivals.
3. Priority ordering, private patient tracking and live status updates.
4. Doctor matching, capacity planning, forecasts and role boundaries.
5. Operational analytics, prediction charts, audit views and report exports.
6. API proxy errors, access checks and safe error handling.
7. JWT cookie renewal and logout.
8. Reception registration, duplicate check-in rejection, assigned doctor login, doctor service, patient tracking and role enforcement.

### Requested workflow outcomes

- **Patient check-in:** Reception registered a synthetic patient and issued a queue token. The UI check-in flow also completed successfully. Existing validation paths were exercised by the suite; the backend QA suite from the previous report includes missing/invalid request coverage.
- **Token and duplicate handling:** The token appeared in the queue and patient tracking link. A second check-in for the same identified patient was rejected with the expected HTTP 409. Priority ordering and live queue positions were exercised.
- **Queue status:** The queue was called, started, and completed. The patient page updated through live status changes and displayed completion.
- **Doctor workflow:** The assigned doctor signed in with a synthetic account created for the browser scenario, viewed assigned work, started service, and completed the visit.
- **Analytics:** Analytics pages, peak-hour and prediction views, operational reports, and staffing/forecast scenarios loaded. The planning scenario exercised sparse/insufficient history behavior. A wholly empty database dashboard was not separately tested in this run.
- **Roles:** Admin, Reception, Doctor, and Manager scenarios exercised their screens and access boundaries. Browser/API assertions and the previous backend suite cover protected actions; role selection in the browser alone was not treated as authorization evidence.
- **Responsive behavior:** The suite checked mobile/tablet/desktop widths, including 375, 768 and 1440 pixel layouts in relevant scenarios.
- **API and browser errors:** Proxy success/error behavior passed. The E2E scripts’ page-error assertions passed, and the dedicated screenshot capture observed 0 `pageerror` events.
- A separate five-page smoke visit (login, Admin, Reception, Doctor and Manager) recorded 0 browser console errors, 0 page errors and 0 HTTP 5xx responses.

**Final workflow failures:** None in the final Playwright run.

One repeat run against the already-used `queuesense_test.public` fixture had 7 passing scenarios and 1 timeout: old synthetic queue rows changed the Admin lifecycle test’s assumptions. The suite then passed 8/8 in a fresh schema. This result is retained in the evidence history below; the failed repeat is not hidden.

## Screenshots and evidence

Real screenshots were captured from the running application using Playwright. They are in [`docs/evidence/`](evidence/):

| Requested evidence | File |
| --- | --- |
| Login page | `login.png` |
| Admin dashboard | `admin-dashboard.png` |
| Reception check-in | `reception-checkin.png` |
| Generated token | `generated-token.png` |
| Live queue | `live.png` |
| Doctor dashboard | `doctor-dashboard.png` |
| Analytics dashboard | `analytics.png` |
| Prediction/model view | `models.png` |
| Mobile layout | `mobile.png` |
| Appointments/arrivals | `queuesense-appointments.png` |
| Browser test output (spec) | `browser-test-results.txt` |
| Browser test output (JUnit) | `browser-test-results.xml` |

The API/browser test result is recorded above as **8 passed, 0 failed** and in the saved spec/JUnit outputs; no separate terminal screenshot was captured. Screenshots show synthetic demonstration data only. The private patient tracking URL and QR secret are not included.

## Errors and resolutions

- Playwright’s Chromium executable was not initially installed. Installed the package’s matching Chromium revision 1243, then reran the browser suite successfully. The download had a transient timeout; Playwright retried and completed installation.
- A first browser screenshot attempt was blocked by the local execution sandbox’s browser process restriction. Repeating the capture with local browser execution permission succeeded; this was an environment restriction, not an application failure.
- During a clean-schema setup attempt, a connection omitted `dbname=queuesense_test` and briefly created the synthetic `test_browser_verify` schema in `queuesense`. I verified it was owned by the local DB owner, contained only the synthetic migration/seed tables created by that command, then removed that exact schema. The existing public application tables were not targeted. I then prepared the clean schema with the database name explicitly set and verified `current_database() = queuesense_test` and `current_schema() = test_browser_verify` before starting the final browser run.
- No application or workflow failures remained in the final run.

## Exact local commands

Run these from the QueueSense project root. Do not run `scripts/start_local.py` for this isolated test setup; it prepares the regular `queuesense` database.

### 1. Start PostgreSQL if it is stopped

```sh
.local/pg-runtime/node_modules/@embedded-postgres/darwin-arm64/native/bin/pg_ctl \
  -D .local/postgres status

.local/pg-runtime/node_modules/@embedded-postgres/darwin-arm64/native/bin/pg_ctl \
  -D .local/postgres -l .local/postgres.log \
  -o "-h 127.0.0.1 -p 55432 -k $PWD/.local" -w start
```

If `status` says the server is already running, skip the `start` command.

### 2. Start FastAPI against the isolated database

Open a terminal at the project root and run:

```sh
.venv/bin/python -c 'import os,secrets,uvicorn; from psycopg.conninfo import make_conninfo; from backend.local_run import configure; os.environ.update({"DATABASE_URL":make_conninfo(configure(),dbname="queuesense_test",options="-c search_path=test_browser_verify"),"ENABLE_DEMO_LOGIN":"true","ENABLE_AUTOMATION":"false","APP_ENV":"development","FRONTEND_ORIGINS":"http://127.0.0.1:3001,http://localhost:3001","JWT_SIGNING_SECRET":secrets.token_urlsafe(32)}); uvicorn.run("backend.app:create_app",factory=True,host="127.0.0.1",port=8001,access_log=False,proxy_headers=False)'
```

This derives the existing restricted local database credentials without printing them and uses a temporary signing key in the API process.

### 3. Build and start the frontend

In another terminal:

```sh
npm run build --prefix frontend
cd frontend
AUTH_API_URL=http://127.0.0.1:8001 \
FRONTEND_ORIGINS=http://127.0.0.1:3001,http://localhost:3001 \
node node_modules/next/dist/bin/next start --hostname 127.0.0.1 --port 3001
```

### 4. Verify and open QueueSense

```sh
curl --fail http://127.0.0.1:8001/health
curl --fail --output /dev/null --write-out 'HTTP %{http_code}\n' http://127.0.0.1:3001/
```

Open **http://127.0.0.1:3001** and use **Explore the demo** for local demo access. API docs are at **http://127.0.0.1:8001/docs**.

### 5. Rerun browser checks

The following uses the owner URL only for the test fixture’s documented traffic-budget reset; the application API itself connects with the restricted runtime role. It targets only `queuesense_test`:

```sh
.venv/bin/python -c "import os,subprocess; from psycopg.conninfo import make_conninfo; from backend.local_run import configure; env={**os.environ,'BASE_URL':'http://127.0.0.1:3001','BROWSER_TEST_DATABASE_URL':make_conninfo(configure(owner=True),dbname='queuesense_test',options='-c search_path=test_browser_verify'),'QUEUESENSE_TEST_PYTHON':'.venv/bin/python','QUEUESENSE_SCREENSHOTS_DIR':'docs/evidence'}; raise SystemExit(subprocess.call(['npm','run','test:browser','--prefix','frontend'],env=env))"
```

## Beginner-friendly Mac instructions

1. Open Terminal and go to the project root:

   ```sh
   cd /path/to/QueueSense
   ```

2. Start PostgreSQL using step 1 above if it is stopped.
3. Open a second Terminal tab and start the backend using step 2.
4. Open a third tab and start the frontend using step 3.
5. Open `http://127.0.0.1:3001` in your browser. Choose **Explore the demo**, then select the role you want to try. No demo passwords need to be guessed or shared.
6. Try reception check-in, then switch to the Doctor workspace and advance the queue. Open a patient tracking link in a separate tab to see live status changes. Use Analytics for waits and predictions.

The test database is synthetic and separate from the regular local database. For a new local user, sign in through the synthetic Admin demo and create a role-specific account in the app’s staff/user administration screen. Do not enter real patient data.

## Manual verification still recommended

- Review the pages in Safari as well as Chromium and confirm the responsive screens at the physical device sizes you plan to use.
- Check the complete empty-dataset dashboard state separately; this run covered sparse/insufficient forecasting history but not an entirely empty clinic schema.
- If using external email, SMS, push or a hosted API gateway, configure test-only providers and verify them separately. They were not enabled here.
- Confirm intended production secrets, HTTPS origins, hosting ingress and backups before any deployment. Local demo login is for this synthetic test setup only.
