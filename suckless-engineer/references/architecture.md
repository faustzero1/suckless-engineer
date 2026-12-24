# Architecture

For consequential decisions record: requirement, constraints, simplest viable option, alternative, tradeoffs, recommendation, migration/rollback, and acceptance test.

Default candidates, not mandates:
- CLI/automation: POSIX shell for small orchestration; Python or Go when parsing, concurrency, or structured data warrants it.
- Systems: C with explicit ownership where appropriate; Rust when memory safety and ecosystem justify it.
- Web: native HTML/CSS/JS, server-rendered templates, optional HTMX with approval. Preserve existing frameworks when replacement offers no clear benefit.
- Services: modular monolith first; Go is a reasonable candidate for network services. SQLite for suitable single-node workloads; evaluate concurrency, durability, replication, and recovery before choosing it.
- Deployment: simple process or single binary when feasible; OCI containers when isolation or deployment requirements justify them. Never promise static linking without checking the actual build.

Identify trust boundaries, data ownership, failure modes, resource limits, and backup/restore needs. Use transactions for related state changes. Add queues, caches, distributed services, or orchestration only for a demonstrated requirement. Avoid global mutable state when it obscures ownership. Define compatibility and migration before changing persisted formats or public APIs.
