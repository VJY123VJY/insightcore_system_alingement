# InsightFlow Contract

InsightFlow may safely assume:
- Incoming data is already validated
- Enforcement has already occurred
- Events represent final outcomes

InsightFlow must not assume:
- Retry guarantees
- Enforcement logic availability
- Authority to influence upstream systems


## Assumptions

- All enforcement is already completed
- Telemetry represents final state
- No retry or replay semantics are guaranteed
