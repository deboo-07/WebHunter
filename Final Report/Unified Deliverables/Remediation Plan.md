# Remediation plan

The row-level source of truth is [week4/remediation-plan.csv](../../week4/remediation-plan.csv). Priorities below are the recorded project priorities, not an agreed development schedule. All owners and target dates remain TBD.

| Priority | Finding | Proposed correction | Verification objective |
|---|---|---|---|
| P1 | F-02 SQL injection | Replace string-built login SQL with parameterized queries or a safe ORM lookup; add regression checks. | Invalid input does not establish an administrator session; normal sign-in still works. |
| P2 | F-03 DOM XSS | Render search input as text, remove unsafe HTML bypasses, apply context-aware encoding, and review token exposure. CSP is defense in depth. | The original marker cannot execute or read the session token; ordinary search works. |
| P2 | F-04 SSRF behavior | Allowlist destinations and schemes, reject loopback/private addresses, revalidate DNS and redirects, and restrict egress. | An unapproved local URL is rejected before any connection; approved image retrieval continues. |
| P2 | F-05 BOLA | Enforce ownership server-side for all basket reads and mutations. | Each synthetic account accesses its own basket only; cross-account reads return 403/404. |

No changes have been applied in the assessment record. Treat the recommendations as proposed work until a responsible owner and date are agreed.
