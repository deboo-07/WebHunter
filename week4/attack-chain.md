# Evidence-backed attack chain

```mermaid
flowchart LR
  A[Attacker sends crafted local search URL] --> B[Victim opens it while logged in]
  B --> C[F-03: DOM XSS runs in app origin]
  C --> D[Script reads bearer token from localStorage]
  D --> E[F-07: retained token replayed after browser-side clearing]
  E --> F[Authenticated API response returned for synthetic account]
```

## Evidence table

| Step | Finding ID | Preconditions | Evidence | Impact demonstrated | Confidence |
|---|---|---|---|---|---|
| 1 | F-03 | Victim opens crafted search URL | week2/evidence/F-03/dom-xss-executed.png; week2/evidence/input-class-validation.json | Screenshot shows the rendered marker; sanitized test summary records script execution in page origin. No raw browser trace was retained. | Confirmed in the recorded lab run |
| 2 | F-03 | Victim is logged in | week3/evidence/F-07/xss-session-chain.png | Script can read localStorage token; value not captured or sent away | Confirmed |
| 3 | F-07 | Previously issued synthetic token is retained by the test harness | week3/evidence/F-07/session-replay.json | After browser copies were cleared, the test harness manually resent the token in Authorization and Cookie headers; API returned HTTP 200. No application logout endpoint was tested. | Confirmed |

This chain was reproduced only with a synthetic account in the local lab. No token was exfiltrated. The response checked was the same synthetic account's email field. The test did not wait for token expiry.

The SQL injection finding independently established a seeded administrator login. It is not combined with the XSS chain because no additional cross-finding transition was needed to demonstrate the impact.
