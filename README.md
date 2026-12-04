# WebHunter — DEPI Project 2

This is the consolidated project pack for the four-week web application and API assessment. It contains the Week 1 baseline materials, the Week 2/3 finding and evidence handoffs, and the Week 4 report and submission records. Remaining test and retest gaps are listed in [SUBMISSION_STATUS.md](SUBMISSION_STATUS.md) and [OPEN_ITEMS.md](OPEN_ITEMS.md).

The team allocation and upload paths are recorded in the [four-week team plan](TEAM_WORK_PLAN.md) and [per-person upload checklist](UPLOAD_CHECKLIST.md).

## Repository structure

See [REPO_STRUCTURE.md](REPO_STRUCTURE.md) for the week-by-week folder layout and owners.

| Week | Focus | Owner(s) |
|---|---|---|
| Week 1 | Application mapping, HTTP inventory, auth/session flow, and Burp setup | رحمه |
| Week 2 | SQL injection, DOM XSS, SSRF, and supporting input checks | إيمان، أحمد، حمد، همام |
| Week 3 | Auth/session analysis, API coverage, and BOLA validation | إيمان، أحمد، حمد، همام |
| Week 4 | Final report, remediation, retest checklist, and submission package | دبيان |

## Scope and evidence rules

Active testing belongs only on the isolated local training instance with synthetic accounts and data. Do not test public URLs without verified authorization. Keep tokens, passwords, hashes, personal data, and unrelated records out of repository evidence.

Each owner should preserve the paths in the upload checklist. Shared maps and inventories have one canonical copy; Week 2/3 owners send their updates to دبيان to integrate without re-adding the same paths.

## Final deliverables

The audience-facing deliverables index is in [Final Report/Unified Deliverables](Final%20Report/Unified%20Deliverables/README.md). It links to the canonical weekly records for the executive summary, full report, attack chain, CVSS worksheet, payload register, evidence index, remediation plan, and retest checklist. Environment reproducibility and other open items are explicitly recorded there; no unverified version or test result is presented as complete.

- [Professional assessment summary](DEPI_Assessment_Professional.pdf) — four-page report summary.
- [English discussion guide](WebHunter_Discussion_Guide_EN.pdf) — the 16-page meeting guide and speaking script; kept separate from the technical report.
