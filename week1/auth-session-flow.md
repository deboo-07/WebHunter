# Authentication and session flow observed

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Juice Shop API (localhost)
  participant DB as Local app database
  B->>A: POST /rest/user/login (email, password)
  A->>DB: Authenticate user
  DB-->>A: User record and basket
  A-->>B: 200 JSON with JWT, basket ID, email
  Note over B: Frontend stores JWT in localStorage and token cookie
  B->>A: Authenticated API call with Authorization: Bearer JWT and Cookie: token=JWT
  A-->>B: User-scoped response
```

## Observations

- A normal synthetic-account login returned HTTP 200.
- Login returned a JWT in the JSON body. The frontend stores it in `localStorage` and in a `token` cookie; requests may carry it in both the `Authorization: Bearer` header and cookie.
- Follow-up verification on 2026-11-28 found that `GET /rest/user/whoami` required the token cookie to identify the user in this observed configuration. The Bearer header alone returned an empty user object; sending both headers returned the synthetic account fields. This is endpoint-specific evidence, not a claim about every API route.
- Logging in twice issues different tokens. No token value was saved in the evidence pack.

This Week 1 note documents the normal session flow and a later reproducibility correction. Security testing results are documented in the later-week materials.

## Flow diagram limits

This is a summarized local flow, not a browser-proxy transcript. The Burp native project remains pending in Community edition.
