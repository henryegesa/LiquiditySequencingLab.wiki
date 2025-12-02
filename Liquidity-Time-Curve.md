# Liquidity-Time Curve

The **Liquidity-Time Curve** measures alignment between:

- available liquidity over time, and
- the timing of obligations.

## Core Functions

For each account:
- Liquidity function \( L_a(t) \)
- Obligation intensity \( O_a(t) \)

Key metrics:
- **Timing mismatch**: when obligations exceed available liquidity.
- **Liquidity stress**: how far an account runs below a desired safety buffer.

These metrics can be compared between:
- Baseline processing, and
- LSI sequencing.

## Reference Files

- `src/models/timing-models/liquidity_time_curve_v1.md`
