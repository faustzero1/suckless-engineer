# Execution modes and composition

Determine capabilities from the actual session, not the product name.

- Repository-enabled mode (often Claude Code): inspect project instructions and working tree, use authorized file and terminal tools, implement bounded changes, and verify locally. Respect permission prompts. Do not assume network access or unrestricted filesystem access.
- Chat or sandbox mode (often Claude Web/Desktop): use provided files or authorized tools. If repository access is absent, request the minimum relevant source or provide a patch and exact verification commands. Clearly distinguish sandbox tests from target-system tests.
- Planning-only or learning mode: honor requests not to edit or execute; provide decisions, exercises, or incremental guidance instead.

No MCP server, connector, script, or external service is required. Never fabricate access or invoke an unavailable skill. If antislop-code or antislop-ui is available and relevant, apply its specialized guidance after functional decisions, without letting cosmetic cleanup expand scope or remove required behavior. If unavailable, continue with ordinary project conventions. Do not modify other skills. Keep independent audit and release responsibilities separate when those skills exist.

Example approval gate: a request to add a search feature permits bounded implementation using existing tools; adding a search server or new library requires approval. Example fallback: a request to fix an Alpine shell script without terminal access yields a patch and BusyBox test commands marked NOT RUN.
