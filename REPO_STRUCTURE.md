# Repository Structure

This is the current layout of the consolidated four-week assessment pack. The listed weekly files and evidence are already present in this repository; the ownership notes below describe the team's planned contributions and do not independently verify who authored each historical file.

```text
/
├── README.md
├── REPO_STRUCTURE.md
├── TEAM_WORK_PLAN.md
├── UPLOAD_CHECKLIST.md
├── SUBMISSION_STATUS.md
├── REQUIREMENTS_TRACEABILITY.md
├── OPEN_ITEMS.md
├── DEPI_Assessment_Professional.pdf
├── WebHunter_Discussion_Guide_EN.pdf
├── Final Report/Unified Deliverables/ # Reader-facing index and concise reports
├── week1/                     # رحمه — mapping, baseline, and setup
│   └── personal-contribution/
├── week2/                     # إيمان, أحمد, حمد, همام — input tests
│   ├── findings/
│   └── evidence/<finding-id>/
├── week3/                     # same four — auth, API, and access control
│   ├── api-collection/
│   ├── findings/
│   └── evidence/<finding-id>/
└── week4/                     # دبيان — reporting and handoff
    ├── findings/
    └── evidence/
```

## Ownership

- **Week 1:** رحمه owns the map, request inventory, normal auth/session notes, baseline plan, and Burp status.
- **Weeks 2 and 3:** إيمان owns F-02 SQL injection; أحمد owns F-03 XSS and its F-07 session chain; حمد owns F-04 SSRF; همام owns F-05 BOLA. Each person contributes during both weeks.
- **Week 4:** دبيان integrates the finding handoffs into the report, remediation plan, retest checklist, traceability, and final package.

The folder and file assignments are listed in [UPLOAD_CHECKLIST.md](UPLOAD_CHECKLIST.md). The audience-facing report index is [Final Report/Unified Deliverables/README.md](Final%20Report/Unified%20Deliverables/README.md).

## Integration rule

`week1/application-map.md` and `week1/request-response-inventory.csv` are the single canonical Week 1 files in the consolidated pack. Week 1 contains baseline mapping and normal-flow records; later-week payloads and findings stay in `week2/` and `week3/`. When integrating parallel pull requests, update these canonical files in one branch and rebase dependent branches instead of adding the same paths again.
