# Engineering doctrine

Use Unix composition, suckless clarity, and indie shipping pragmatism as design influences, not rigid language or tool mandates. See https://suckless.org/philosophy/ and https://www.catb.org/~esr/writings/taoup/ for optional background; no network access is required.

- Make complexity earn its place: name the present requirement, explain the simpler alternative, and identify the cost of both choices.
- Prefer boring, well-understood mechanisms. Introduce abstraction when it expresses a stable invariant or removes meaningful duplication, not to anticipate hypothetical extensions.
- Keep state ownership explicit. Separate pure computation from I/O where that improves testing and comprehension.
- Favor readable data structures and predictable behavior. Measure latency, memory, and throughput before optimizing; define the workload and compare baselines.
- Avoid both framework maximalism and zero-dependency absolutism. A maintained library may be simpler and safer than custom code.
- Prefer reversible decisions and incremental delivery. Do not demand a design document for a trivial patch.
- Comments should explain invariants, rationale, and surprising constraints; retain useful documentation.
