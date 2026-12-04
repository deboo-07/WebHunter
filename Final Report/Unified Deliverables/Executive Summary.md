# Executive summary

## Assessment

The team performed a limited manual web and API assessment of an isolated OWASP Juice Shop `20.4.0-SNAPSHOT` instance at `127.0.0.1:3000`. Synthetic accounts and objects were used. A temporary tester-controlled SSRF sink ran at `127.0.0.1:3001`. The assessment period recorded in the full report is 23–28 November 2026.

Neither supplied public URL was actively tested. The findings in this package apply only to the local training application and must not be attributed to a public service or its operator.

## Results

Three findings received CVSS v4.0 Base scores: SQL injection enables a seeded administrator login bypass (9.3 Critical); search-page DOM XSS can read a logged-in browser token (5.1 Medium); and one synthetic account can read another synthetic account's known populated basket (6.9 Medium). The profile-image feature also made a server-side request to the controlled loopback sink. No confidentiality, integrity, or availability impact was demonstrated for that behavior, so F-04 remains unscored.

The team also recorded supporting observations and bounded checks. An unsupported local development route returned a stack trace (F-01); an authenticated user could explicitly request that user's own password hash (F-06); a previously issued synthetic token remained accepted after browser-side clearing in the tested request configuration (F-07); and the local `/ftp/` path displayed a directory index (F-08). These observations do not expand the scored finding count.

## Remediation and status

The proposed priorities are parameterized database queries for F-02, safe rendering and reduced token exposure for F-03, server-side basket ownership checks for F-05, and allowlisted outbound image requests for F-04. No application fixes are recorded. All four retest rows remain `NOT RETESTED`; remediation owners and target dates remain TBD.

The native Burp project is pending. CSRF remains unproven, rate-limit coverage is incomplete, and LFI/RFI, JWT tampering/fixation, and broad business-logic coverage were not completed or were not comprehensive.

## Authoritative detail

For technical steps, impact boundaries, vectors, evidence, and references, see the [canonical detailed report](../../week4/final-report.md). The [CVSS worksheet](../../week2/cvss-worksheet.md), [attack-chain evidence](../../week4/attack-chain.md), [remediation plan](../../week4/remediation-plan.csv), and [retest checklist](../../week4/retest-checklist.csv) remain the source records.
