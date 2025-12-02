# Flow Optimization Engine (FOE)

The **Flow Optimization Engine (FOE)** chooses *how* and *where* events execute once the Sequencing Graph has chosen *when* they should occur.

## Purpose

Given:
- a sequenced set of events,
- multiple possible rails or routes,

FOE selects the execution route for each event to minimize a composite cost:

- fees + FX cost
- delay / time cost
- risk cost
- liquidity cost

subject to:
- capacity constraints,
- feasibility / policy constraints,
- regulatory or corridor restrictions.

## Reference Files

- `src/models/flow-optimization/foe_rules_v1.md`
