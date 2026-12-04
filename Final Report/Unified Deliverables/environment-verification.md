# Environment verification and reproducibility

## Verified in the assessment records

- Application reported in the final report: OWASP Juice Shop `20.4.0-SNAPSHOT`.
- Application endpoint: `http://127.0.0.1:3000`.
- Controlled SSRF sink used for one request: `http://127.0.0.1:3001`.
- Test accounts and basket data were synthetic and created by the assessment team.
- The report records a local build from the official Juice Shop repository bound to loopback.

## Still required for an exact replay

The pack does not identify the exact application source commit or immutable container image digest used during the historical assessment. The setup note gives a Docker image name without pinning a version. Do not label that command as reproducing `20.4.0-SNAPSHOT`, and do not substitute a guessed image tag.

Before treating the environment as reproducible, record:

1. The exact source commit or immutable image digest actually tested.
2. The version reported by the running application and the date verified.
3. The container/image identifier and loopback port binding observed at runtime.
4. The synthetic account and test-data setup procedure, without saving credentials or tokens.
5. The sink listener configuration and the one-request counter evidence for F-04.

Suggested commands for the operator to run in the approved local lab:

```sh
docker ps --no-trunc
docker inspect <container-name> --format '{{.Image}} {{.Config.Image}} {{json .NetworkSettings.Ports}}'
docker image inspect <image-id> --format '{{.Id}} {{index .RepoDigests 0}}'
```

Replace placeholders only with values observed from the actual environment. Do not commit credentials, populated session variables, production endpoints, or an unpinned `latest` image as proof of reproducibility.

## Current status

**PENDING** — historical results remain valid as recorded for their local test run, but an exact environment replay has not been established from the repository artifacts alone. This is documentation of a gap, not a new environment test.
