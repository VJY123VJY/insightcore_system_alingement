# System Alignment: InsightCore ↔ InsightBridge ↔ InsightFlow

## Purpose
This document defines how InsightCore, InsightBridge, and InsightFlow
coexist and interact without violating system boundaries.

---

## System Overview

### InsightCore (Truth Layer)
- Defines orchestration rules and invariants
- Acts as the single source of truth
- Is read-only for all other systems

### InsightBridge (Execution Layer)
- Enforces decisions defined by InsightCore
- Applies validation and failure handling
- Does not modify Core logic

### InsightFlow (Consumption Layer)
- Consumes validated telemetry
- Performs analytics and visualization
- Does not influence enforcement

---

## Trust Direction
InsightCore → InsightBridge → InsightFlow

Reverse dependencies are not allowed.
