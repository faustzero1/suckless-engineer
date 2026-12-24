# Release report
Lead with BLOCK / READY FOR APPROVAL / PUBLISHED. Include version, source revision or snapshot hash, intended audience, scope and exclusions. List artifacts with paths, target, size and SHA-256 only if actually generated.

Use a compact gate table: gate | mandatory? | status | evidence (command, exit code, log location or source reference). Distinguish observed results, user-reported results and inference. List blockers with IDs, impact, owner/next action and acceptance test. Report deferred issues, untested targets and limitations. Include proposed release notes and rollback/withdrawal plan when relevant.

For READY FOR APPROVAL, request approval for specific publication actions and destination; do not publish. For BLOCK, give the smallest next action that clears the highest-priority blocker. For PUBLISHED, provide verified remote identifiers and any partial failure. Never fabricate hashes, logs, test counts or approval.

Example: CLI has 14 passing mocked tests but unresolved high-severity false PASS and no musl runtime test. Verdict BLOCK for client audits. Prepare only a local candidate if authorized; defer HTML reporting, fix correctness via implementation skill, rerun independent review and target checks before approval.
