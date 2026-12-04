# WebHunter final deliverables

This folder is the audience-facing index for the assessment. The weekly source records remain canonical so evidence and finding details are not maintained in conflicting copies.

## Deliverable set

| Deliverable | Canonical source | Status |
|---|---|---|
| Executive summary | [Week 4 executive summary](../../week4/executive-summary.md) | Ready; local lab only |
| Unified technical report | [Week 4 final report](../../week4/final-report.md) | Ready for the documented scope |
| Attack chain analysis | [Week 4 attack chain](../../week4/attack-chain.md) | Evidence-backed F-03/F-07 chain |
| CVSS scores | [Week 2 CVSS worksheet](../../week2/cvss-worksheet.md) | Three scored findings; F-04 unscored |
| Payload and test register | [Week 2 payload log](../../week2/payload-log.csv) | Includes controls and bounded outcomes |
| Evidence index | [Week 4 evidence index](../../week4/evidence/README.md) | Evidence resides in Week 2 and Week 3 folders |
| Remediation plan | [Week 4 remediation plan](../../week4/remediation-plan.csv) | Actions proposed; owners and dates TBD |
| Retest checklist | [Week 4 retest checklist](../../week4/retest-checklist.csv) | All applicable entries remain NOT RETESTED |
| Environment and reproducibility | [Environment verification gap](environment-verification.md) | Exact tested image digest/commit is not recorded |
| Requirements and open items | [Traceability](../../REQUIREMENTS_TRACEABILITY.md), [open items](../../OPEN_ITEMS.md) | Incomplete areas labeled |

The root [professional PDF](../../DEPI_Assessment_Professional.pdf) is a four-page summary. The editable Markdown report is the detailed canonical report; the PDF is not a verbatim replacement.

The root [English discussion guide](../../WebHunter_Discussion_Guide_EN.pdf) is a separate meeting aid with a speaking script and anticipated questions. Use the canonical report and its linked evidence for technical details.

## Assessment boundary

The assessed target was the local OWASP Juice Shop 20.4.0-SNAPSHOT instance on `127.0.0.1:3000`, with synthetic accounts and a temporary controlled sink on `127.0.0.1:3001`. The supplied public URLs were not actively tested. No fixes were applied, so no post-fix retest is claimed.

## Publication checklist

- Confirm this folder links to the canonical current report and worksheets.
- Export separate PDFs only from the reviewed canonical sources; record the source revision and export date.
- Replace TBD owners/dates only after agreement with the responsible developers.
- Record a fixed build and actual evidence before changing any retest status.
- Never include tokens, passwords, hashes, real-user data, or unsanitized local paths.
