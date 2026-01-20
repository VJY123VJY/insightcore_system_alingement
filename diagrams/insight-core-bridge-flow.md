# Insight System Architecture

[ InsightCore ]
     |
     |  Truth + Invariants
     v
[ InsightBridge ]
     |
     |  Enforced & validated telemetry
     v
[ InsightFlow ]


## Diagram Justification

- Core → Bridge: Bridge enforces decisions but does not derive them
- Bridge → Flow: Flow observes outcomes but cannot influence execution
- No reverse arrows: Prevents feedback loops and truth corruption
