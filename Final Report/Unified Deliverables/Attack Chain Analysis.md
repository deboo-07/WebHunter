# Evidence-backed attack chain

## Chain

```text
Crafted local search URL
        ↓ victim consciously opens it while logged in
F-03 DOM XSS executes in the application origin
        ↓
Script reads the synthetic token from localStorage
        ↓ test harness retains it in memory; browser token and cookie are cleared
F-07 replay of the same synthetic token returns HTTP 200
        ↓
The API returns the same synthetic account's email field
```

## Evidence and limits

| Step | Evidence | Demonstrated result | Limit |
|---|---|---|---|
| Search DOM XSS | `week2/evidence/F-03/dom-xss-executed.png`; `week2/evidence/input-class-validation.json` | Screenshot shows the rendered marker; sanitized test summary records marker execution and token readability. | No raw browser trace, real victim, or external delivery is included. |
| Token readability | `week3/evidence/F-07/xss-session-chain.png` | The script could read a synthetic localStorage token. | The token value was not captured in the report or transmitted elsewhere. |
| Replay | `week3/evidence/F-07/session-replay.json` | The previous token was accepted after browser-side clearing; HTTP 200. | The test did not wait for expiry. Authentication notes indicate the cookie was required for user identification on the tested `whoami` route. |

The chain combines F-03 with supporting evidence F-07. F-07 is not scored separately. It was reproduced only in the local lab with a synthetic account. It is not a phishing exercise, a JWT signature-forgery test, or proof of impact to real users. SQL injection and BOLA are independent findings and are not included as steps in this chain.

See the canonical [Week 4 attack-chain record](../../week4/attack-chain.md), [F-03 evidence](../../week2/evidence/F-03/dom-xss-executed.png), and [session replay summary](../../week3/evidence/F-07/session-replay.json).
