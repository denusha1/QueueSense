# QueueSense GitHub Release Checklist

**Reviewed:** 6 December 2026

## Repository identity and structure

- [x] Confirmed the project repository root is the inner QueueSense checkout (this repository root contains `backend/`, `frontend/`, `database/`, `docs/`, `api-management/`, and `.github/`).
- [x] Confirmed local branch is `main` and tracks `origin/main`.
- [x] Confirmed `origin` is `https://github.com/denusha1/QueueSense.git`.
- [x] Read GitHub `refs/heads/main`: it was `990112c2faa02c0f3cd9133645a65bf9a89494fd`, matching local `main` before this release commit.
- [x] Confirmed the remote-tracking tree contains actual QueueSense source directories, not only a gitlink.
- [x] Left the outer workspace repository unchanged. It has no remote, no `.gitmodules`, and records `QueueSense` as mode `160000`; it is not the publication repository.
- [x] Preserved the inner repository metadata and commit history. No flattening or nested `.git` removal was needed.

## Files and secrets

- [x] Reviewed the pending reports and evidence before staging.
- [x] `.gitignore` excludes `.venv/`, `node_modules/`, `.env*` (except `.env.example`), `.local/`, `.next/`, caches, reports and `.DS_Store`.
- [x] The example environment template is retained; no actual `.env` files are included in the pending changes.
- [x] Removed machine-specific absolute home paths from the report and JUnit evidence.
- [x] No credential-like values were found in the pending report/test-output files. A common-format pattern scan across 15 reachable commits matched only the environment template, test workflows, launcher code and deployment examples; no actual credential was identified. No dedicated gitleaks/trufflehog scan was available.
- [x] No tracked file over 10 MiB was found. The new screenshots total about 6.8 MiB; each is under 1 MiB.

## Commit and publication

- [x] Changes are confined to QA/local verification documentation and its synthetic screenshots/test results; application source is unchanged.
- [x] Reviewed the staged paths and diff; only the report/checklist/evidence files were included.
- [x] Release content commit on `main`: `fa89f01a86ff04bf0ac6e658cc025c1ba435e293` (`Add QA and local verification evidence`).
- [x] Pushed to `origin main` as a fast-forward; no force push.
- [x] Fetched GitHub `main` after the push and verified it matched the release commit. The remote tree contains root `README.md`, `backend/`, `frontend/`, `database/`, `api-management/`, and the release files; no mode-160000 entries were present.

## Expected published additions

- `docs/QUALITY_ASSURANCE_REPORT.md`
- `docs/LOCAL_VERIFICATION_REPORT.md`
- `docs/evidence/` (real synthetic browser screenshots and test result files)
- `docs/GITHUB_RELEASE_CHECKLIST.md`

## Remaining manual checks

- Review the GitHub repository page while signed in and confirm the README renders as expected.
- Confirm branch protection and any repository-specific release settings in GitHub.
- If a credential is later found in older Git history, rotate it; `.gitignore` does not remove secrets from past commits.
