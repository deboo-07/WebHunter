# F-07 — Previously issued token remains accepted after browser-side clearing

**Classification:** confirmed session behavior; reported as part of the F-03 XSS-to-session chain, not separately scored.

In a synthetic local session, the XSS script could read the bearer token from localStorage. The test then cleared localStorage and the token cookie in the browser, kept the synthetic token in test memory, and manually sent it again in both the `Authorization` header and `Cookie: token` header to GET /rest/user/whoami?fields=email. The API returned HTTP 200 for the same synthetic account. The app source observed at the time configured a six-hour token expiry; the exact source commit was not captured and the test did not wait for expiry.

No logout endpoint was called. No token value was printed or saved, and no network exfiltration was performed. The replay shows that this token remained accepted when manually presented after its browser-side copies were cleared. It does not demonstrate the behavior of an application logout endpoint or prove how every deployment handles revocation.

Evidence: `../evidence/F-07/xss-session-chain.png` and `../evidence/F-07/session-replay.json`.

Recommended improvement: use a session design that supports server-side revocation or token rotation when logout is expected to invalidate a session, reduce token lifetime, and avoid exposing bearer tokens to same-origin script.

Retest: NOT RETESTED.
