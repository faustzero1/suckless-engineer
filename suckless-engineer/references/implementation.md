# Implementation and verification

Inspect before editing. For Git repositories use read-only status/diff commands if available; do not reset, clean, stash, commit, or push unrelated work. Do not overwrite unexpected changes. Keep patches bounded and preserve public behavior unless approved.

Implement explicit input validation, error handling, resource cleanup, and safe defaults. Treat external data as untrusted. Use parameterized queries, context-appropriate escaping, authorization checks at trust boundaries, and established cryptographic libraries. Never embed credentials or print secrets. Apply timeouts and resource limits where relevant; retry only when safe and bounded.

Verification sequence: reproduce existing failure or define acceptance test; implement; run focused checks; run appropriate broader tests/build/lint; inspect diff. Test normal behavior, boundaries, malformed inputs, failure paths, and regression cases proportional to risk. For security-sensitive changes include negative authorization tests. For performance claims use representative measurements. Do not run unknown scripts or tests with destructive side effects without inspecting and obtaining appropriate authorization.

Report checks as PASS, FAIL, or NOT RUN, with command and concise evidence. Separate observed failures from hypotheses. If blocked, give the smallest next diagnostic. Never label a prototype production-ready without evidence of the relevant operational requirements.
