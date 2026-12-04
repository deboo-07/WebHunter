# CVSS v4.0 score register

Scores below are the Base scores recorded in the assessment worksheet. The FIRST calculator was used in the recorded scoring review. The vectors describe the selected scenario and demonstrated impact; scores are not exploit probabilities or financial-loss estimates. No environmental adjustment is recorded.

| Finding | Score | Vector | Scoring note |
|---|---:|---|---|
| F-02 SQL injection login bypass | 9.3 Critical | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N` | Administrator authentication was demonstrated. No availability impact was demonstrated, so VA is None. No administrative data was changed. |
| F-03 Search DOM XSS and token access | 5.1 Medium | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:N/VI:N/VA:N/SC:L/SI:L/SA:N` | A user must consciously open a crafted link (UI:A). The evidence used a synthetic session; no token was exfiltrated. |
| F-04 Authenticated SSRF behavior | Not scored | — | The controlled loopback sink received a request; no confidentiality, integrity, or availability consequence was demonstrated. |
| F-05 Read-only basket BOLA | 6.9 Medium | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N` | Account registration was self-service; the demonstrated outcome was limited read access to one known synthetic basket. |

## Metric corrections recorded on 28 November

- F-02 availability changed from Low to None because availability impact was not demonstrated; the score remained 9.3.
- F-03 user interaction is Active because exploitation requires a conscious crafted-link click.
- F-05 privileges required is None because an attacker can create a basic account through self-service registration in the tested app.
- F-04 remains unscored pending evidence of impact.

F-01, F-06, F-07, and F-08 are supporting observations or chain evidence and do not receive separate Base scores in the current pack. See the [canonical worksheet](../../week2/cvss-worksheet.md) and [full report](../../week4/final-report.md) for the recorded rationale.
