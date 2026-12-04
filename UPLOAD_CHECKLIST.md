# Upload Checklist by Team Member

This is the consolidated repository path index for the six-person work plan. The listed project files are already present in this branch. Preserve these canonical paths when making follow-up edits; integrate shared Week 2/3 records once rather than creating duplicate copies.

## رحمه — Week 1

- `week1/README.md`
- `week1/application-map.md`
- `week1/request-response-inventory.csv`
- `week1/auth-session-flow.md`
- `week1/http-fundamentals.md`
- `week1/test-plan.md`
- `week1/BURP_PROJECT_STATUS.md`
- `week1/team-allocation.md`
- `week1/personal-contribution/README.md`
- `week1/personal-contribution/app_map.md`
- `week1/personal-contribution/auth_session_flow.md`
- `week1/personal-contribution/request_table.md`
- `week1/personal-contribution/test_plan.md`

## إيمان — SQL injection (F-02) and supporting auth observations

- `week2/findings/F-02-sqli-auth-bypass.md`
- `week2/evidence/F-02/reproduction.json`
- `week2/evidence/F-02/sql-injection-login.png`
- `week2/findings/F-01-verbose-error-observation.md`
- `week2/evidence/F-01/reproduction.md`
- `week2/evidence/F-01/error-response-redacted.png`
- `week2/evidence/F-01/error-handling-challenge.png`
- `week2/evidence/F-01/home-catalog.png`
- `week3/findings/F-06-own-password-hash-observation.md`
- `week3/evidence/F-06/password-field-redacted.png`

Add إيمان's rows/references to the shared Week 2/3 files listed below; send the changes to دبيان for merging.

## أحمد — DOM XSS (F-03), session chain (F-07), and F-08 evidence review

- `week2/findings/F-03-dom-xss.md`
- `week2/evidence/F-03/dom-xss-executed.png`
- `week3/findings/F-07-client-only-session-clear.md`
- `week3/evidence/F-07/session-replay.json`
- `week3/evidence/F-07/xss-session-chain.png`
- `week2/evidence/F-08/http-history.png`
- `week2/evidence/F-08/directory-listing.png`

F-08 is an unscored supporting observation, not a fifth scored finding. Add أحمد's rows/references to the shared Week 2/3 files below and send the changes to دبيان.

## حمد — SSRF (F-04)

- `week2/findings/F-04-authenticated-ssrf.md`
- `week2/evidence/F-04/controlled-local-sink.png`

Add حمد's F-04 and harmless upload-check rows/references to the shared Week 2/3 files below and send the changes to دبيان.

## همام — BOLA (F-05)

- `week3/findings/F-05-bola-basket-read.md`
- `week3/evidence/F-05/cross-account-basket.png`

Add همام's BOLA preparation/results and traversal-check rows/references to the shared Week 2/3 files below and send the changes to دبيان.

## Shared Week 2/3 files — each lead contributes; دبيان uploads the merged copy

- `week2/README.md`
- `week2/test-plan.md`
- `week2/payload-log.csv`
- `week2/cvss-worksheet.md`
- `week2/evidence/README.md`
- `week2/evidence/input-class-validation.json`
- `week2/findings/README.md`
- `week3/README.md`
- `week3/test-plan.md`
- `week3/api-inventory.csv`
- `week3/auth-session-matrix.csv`
- `week3/api-collection/README.md`
- `week3/api-collection/collection-template.json`
- `week3/evidence/README.md`
- `week3/evidence/api-validation.json`
- `week3/findings/README.md`

## دبيان — Week 4 and final repository handoff

Upload all Week 4 deliverables:

- `week4/README.md`
- `week4/final-report.md`
- `week4/final-report-template.md`
- `week4/executive-summary.md`
- `week4/attack-chain.md`
- `week4/remediation-plan.csv`
- `week4/retest-checklist.csv`
- `week4/demo-checklist.md`
- `week4/findings/README.md`
- `week4/evidence/README.md`

Also upload/update the project-level files:

- `README.md`
- `SUBMISSION_STATUS.md`
- `OPEN_ITEMS.md`
- `REQUIREMENTS_TRACEABILITY.md`
- `TEAM_WORK_PLAN.md`
- `UPLOAD_CHECKLIST.md`
- `REPO_STRUCTURE.md`
- `DEPI_Assessment_Professional.pdf`
- `WebHunter_Discussion_Guide_EN.pdf` — English discussion guide and speaking script.

The audience-facing Week 4 index and supporting documents are in `Final Report/Unified Deliverables/`:

- `Final Report/Unified Deliverables/README.md`
- `Final Report/Unified Deliverables/Executive Summary.md`
- `Final Report/Unified Deliverables/Unified Pentest Report.md`
- `Final Report/Unified Deliverables/Attack Chain Analysis.md`
- `Final Report/Unified Deliverables/CVSS Scores.md`
- `Final Report/Unified Deliverables/Payloads and Test Register.md`
- `Final Report/Unified Deliverables/Evidence Index.md`
- `Final Report/Unified Deliverables/Remediation Plan.md`
- `Final Report/Unified Deliverables/Retest Checklist.md`
- `Final Report/Unified Deliverables/environment-verification.md`

Keep the reusable templates at their existing paths: `week2/local-lab-setup.md`, `week2/finding-template.md`, `week3/api-finding-template.md`, and `week3/bola-poc-template.md`.

The root PDF is a four-page summary, not a verbatim export of `week4/final-report.md`. The detailed Markdown report is canonical. There is no `week4/final-report.pdf` in the current pack.
