# Unix and portability

Inspect the actual environment first. For Alpine targets prefer musl, BusyBox ash, apk, OpenRC, and doas; do not assume GNU tools, glibc, Bash, sudo, or systemd. Other targets may legitimately require different tools.

- Use POSIX sh for portable scripts; quote expansions, use printf, check exit status, handle temporary files safely, and clean up with traps where needed. Do not rely on pipefail in portable sh. Avoid parsing ls or using eval on untrusted input.
- Verify utility flags against target implementations; do not assume GNU sed, grep, date, or readlink options. Test on BusyBox and the intended runtime before claiming portability.
- For C, select the required language standard, check allocations and integer bounds, define ownership, handle partial I/O and errors, and use compiler warnings and sanitizers when supported.
- Respect standard streams, meaningful exit codes, predictable CLI flags, and documented configuration precedence. Send diagnostics to stderr when stdout is machine-readable.
- Prefer unprivileged execution. Do not install packages, modify host services, or escalate privileges without authorization.
- Use Makefiles when appropriate; distinguish POSIX make from GNU-specific features. Document platform assumptions and verify builds on supported targets.
