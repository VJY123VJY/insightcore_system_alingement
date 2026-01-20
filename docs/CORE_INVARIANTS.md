# InsightCore Invariants

InsightCore guarantees:
- Deterministic orchestration behavior
- Explicit and predictable state transitions
- Centralized decision-making

InsightCore assumes:
- Downstream systems will not reinterpret logic
- Its outputs are enforced as-is

InsightCore must never be coupled to:
- Transport layers (HTTP, queues)
- Enforcement or gateway logic
- Telemetry consumers


## Explicit Invariants (Derived from SOMA-Orchestrator)

- State transitions are monotonic (no rollback without explicit compensation)
- Orchestration decisions are idempotent per event ID
- Execution ordering is deterministic for identical inputs
- Core never performs side-effects (execution is externalized)

These invariants must be preserved by all downstream systems.
## Assumptions

- Downstream systems do not mutate Core decisions
- Consumers treat Core output as authoritative
- Execution failures are handled outside Core
