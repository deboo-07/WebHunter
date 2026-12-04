# Evidence index

The canonical index is [week4/evidence/README.md](../../week4/evidence/README.md). Original screenshots and response summaries reside under `week2/evidence/` and `week3/evidence/`, not solely in the Week 4 folder.

| Finding / item | Primary evidence | Evidence type and boundary |
|---|---|---|
| F-02 | `week2/evidence/F-02/reproduction.json`; `sql-injection-login.png` | Sanitized API comparison plus application screenshot. JWT values were not recorded. |
| F-03 | `week2/evidence/F-03/dom-xss-executed.png`; `week2/evidence/input-class-validation.json` | Screenshot shows the rendered marker; sanitized summary records browser execution and token-read checks. No raw browser trace was retained. |
| F-04 | `week2/evidence/F-04/controlled-local-sink.png` | Controlled sink screenshot; one localhost request only. |
| F-05 | `week3/evidence/F-05/cross-account-basket.png`; `week3/evidence/api-validation.json` | Sanitized summary derived from the API response; one synthetic product row. |
| F-06 | `week3/evidence/F-06/password-field-redacted.png`; `reproduction.json` | Redacted own-account field summary; no other user's hash requested. |
| F-07 | `week3/evidence/F-07/xss-session-chain.png`; `session-replay.json` | Sanitized session-chain and replay summaries; token retained only in test memory. |
| F-08 | `week2/evidence/F-08/directory-listing.png`; `http-history.png` | Browser view and cropped Burp record for local `/ftp/`; only `legal.md` was opened. |

The screenshots for F-05, F-06, and F-07 are explicitly labeled sanitized summaries, not raw HTTP captures. Sensitive values must remain redacted in any exported copy.
