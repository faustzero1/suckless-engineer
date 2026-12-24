# Release gates
Define mandatory gates before running checks; use PASS, FAIL, NOT RUN, or N/A with rationale. A missing mandatory gate blocks release. A nonmandatory unsupported target may be explicitly excluded from claims.

| Gate | Required evidence |
|---|---|
| Scope | User-facing contract, acceptance criteria, exclusions and supported targets |
| Source | Exact commit or snapshot digest, dirty diff accounted for, no unintended changes |
| Correctness | Actual test commands, exit status, regression tests for fixed findings, representative integration checks |
| Security | Relevant independent review, unresolved findings, dependency and secret checks appropriate to threat model |
| Build | Clean build using declared toolchain and dependencies; actual output and exit status |
| Artifact | Inspect archive contents, hash final bytes, install/run/uninstall or equivalent in clean target environment |
| Docs | Commands match tested artifact; dependencies, limitations, license and compatibility accurate |
| Operations | For services: health check, migration/rollback, backup/restore and resource/security boundaries as applicable |

Block critical/high unresolved issues, incorrect advertised behavior, unknown provenance, exposed secrets, failed mandatory checks and missing evidence. Medium/low issues may be deferred only with explicit rationale, impact, workaround and user acceptance when material. Do not relabel a failing gate N/A to ship. Passing mocked tests does not prove integration. A local DNS fixture does not prove public DNS or Alpine behavior. Require target-specific verification for each advertised platform. For an experimental preview, narrow claims and gates to its actual safe intended use; never hide known defects.
