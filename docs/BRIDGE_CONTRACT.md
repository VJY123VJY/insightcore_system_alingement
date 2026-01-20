# InsightBridge Contract

InsightBridge responsibilities:
- Enforce InsightCore decisions without modification
- Fail closed when input or state is invalid
- Remain restart-safe and deterministic

InsightBridge must not:
- Recalculate Core decisions
- Mutate Core state
- Depend on InsightFlow behavior


## Assumptions

- InsightCore output is correct and complete
- InsightFlow does not require enforcement context
- Network failures are treated as hard failures
