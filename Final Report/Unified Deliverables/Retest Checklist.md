# Retest checklist

The authoritative row-by-row checklist is [week4/retest-checklist.csv](../../week4/retest-checklist.csv). Each of its four rows currently says `None applied` and `NOT RETESTED`; evidence paths and retest dates are blank.

| Finding | Expected fixed behavior | Normal-function check |
|---|---|---|
| F-02 | Original SQLi case no longer authenticates as administrator. | Valid synthetic credentials still sign in; invalid credentials are rejected. |
| F-03 | Search input renders as text; the marker does not execute and cannot read the token. | Normal searches continue to render expected results. |
| F-04 | An unapproved loopback URL is rejected before the server makes a connection. | An approved image source still works. |
| F-05 | Account A cannot read account B's basket, and vice versa. | Each account can read its own basket. |

For each future retest, record the fixed build identifier, date, environment, original case, observed result, sanitized evidence, normal-function check, and pass/fail/partial conclusion. Rechecking the vulnerable build is revalidation, not a post-fix retest.
