# Payload and test register

## Canonical record

The row-level input/test register is maintained in [week2/payload-log.csv](../../week2/payload-log.csv). The controlled API reproduction records and expected/observed outcomes are referenced by the [Week 2 test plan](../../week2/test-plan.md). This page summarizes how to read those records; it does not add new tests.

## Recorded outcomes

| Class | Recorded input class | Outcome |
|---|---|---|
| SQL injection | Login email field, controlled boolean-condition cases | Two requests returned HTTP 200 as the seeded administrator; baseline cases returned 401. Other recorded variations failed. |
| DOM XSS | Harmless marker in the search query | Executed in the local browser; token readability was checked in a synthetic session. No exfiltration. |
| SSRF behavior | Authenticated profile-image URL to the local test sink | Sink received one request and endpoint returned 302; no impact demonstrated. |
| File upload | Harmless 25-byte text file | HTTP 204; persistence or execution not demonstrated. |
| Path traversal | One encoded-slash case against the local file route | HTTP 403; no file contents returned. |
| CSRF / LFI | No proof payload submitted | Not run; LFI candidate route had a destructive side effect. |
| RFI | No relevant include flow identified | Not applicable to the observed routes. |

## Handling rules

The payload log is restricted to the authorized local training host. It must not be replayed against the public websites. Keep account identifiers, tokens, passwords, hashes, and basket identifiers out of exported evidence. Retain unsuccessful controls because they bound the conclusion and help distinguish confirmed from unconfirmed behavior.
