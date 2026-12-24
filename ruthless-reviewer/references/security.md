# Security and dependency review
Identify assets, actors, entry points, privilege boundaries and untrusted data. Trace source to sink and check whether controls actually apply on every relevant path. Avoid claiming exploitability without prerequisites and evidence.
- Validate authentication and object-level authorization separately; check default-deny, tenant isolation, session handling and privilege escalation paths.
- Inspect command/SQL/template injection, path traversal, symlink races, unsafe deserialization, SSRF, output encoding and terminal escape injection. Use context-specific escaping and structured APIs. For generated HTML, escape untrusted DNS and other external text; inspect attribute and URL contexts separately.
- Check secret storage, logging, TLS verification, randomness, crypto API choices, sensitive data retention and least privilege. Never print real secrets.
- Check input and resource limits, timeouts, decompression, parser complexity and denial-of-service conditions.
- Inspect direct and transitive dependencies, lockfiles, source provenance, build scripts, update policy, license compatibility and runtime privileges. Zero third-party packages does not mean zero external dependencies. Verify advisory claims against authoritative current data when access is authorized; otherwise mark advisory status unknown.
- Use synthetic local fixtures for reproduction. Do not probe third-party or production systems without explicit authorization. Report impact, prerequisites and remediation without exposing sensitive data.
