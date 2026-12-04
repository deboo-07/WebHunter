# Open items and acceptance criteria

| Item | Current status | Evidence needed for closure |
|---|---|---|
| CSRF | Not run; outcome undetermined. A normal profile update was observed, but no hostile cross-site request was submitted. | In the authorized local lab, document the relevant protection and test whether a cross-site request can change profile data while a normal same-site update still works. |
| Login rate limiting | Incomplete. One failed login returned HTTP 401. | Record the configured policy and defensive test results showing that it is enforced while legitimate sign-ins remain available. |
| Native Burp project | Pending. The package contains the Community-edition status and exported evidence. | Include a genuine native project saved by an edition that supports project files, if required by the rubric. |
| Post-fix retest | Pending. No fixed build is identified in the submitted evidence. | Record the fixed build, corrected behavior, checks of normal functionality, and a pass or fail for each applicable finding. |
| Exact environment identity | Pending. The historical app commit or immutable image digest is not recorded. | Capture the actual tested source commit or image digest, app-reported version, runtime port binding, and verification date from the approved local lab. See `Final Report/Unified Deliverables/environment-verification.md`. |
| PDF provenance | Pending. The root PDF is a four-page summary; its source revision and export date are not recorded in the repository. | Record the canonical source revision and export date when the PDF is next regenerated; check its key findings/statuses against the Markdown report. |
