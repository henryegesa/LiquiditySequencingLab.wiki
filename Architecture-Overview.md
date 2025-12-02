# LSI Architecture Overview

The Liquidity Sequencing Infrastructure is organized into layered components.

## Layers

1. **Ingress Layer**
   - Accepts events (payroll, remittance, card, account movements).
   - Normalizes them into a canonical event schema.

2. **Sequencing Engine**
   - Builds sequencing graphs from events.
   - Uses timing windows, priorities, and dependencies.
   - Ensures liquidity constraints are respected over time.

3. **Flow Optimization Engine (FOE)**
   - Chooses *how* events execute across rails and routes.
   - Optimizes fees, FX, delay, risk, and liquidity usage.

4. **Settlement & Routing Layer**
   - Maps sequenced events to actual rails (ACH, card, wires, wallets, RTGS).
   - Handles FX rules, corridor specifics, and cut-off times.

5. **State & Ledger Layer**
   - Tracks balances, commitments, holds, and executed events.
   - May use ledgers, event stores, or hybrids.

6. **Interfaces**
   - Public APIs for products built on LSI.
   - Admin and analytics interfaces for monitoring and operations.

## Reference Files

- `src/architecture/lsi_architecture_overview.md`
- `src/architecture/components.md`
- `src/architecture/deployment.md`

## Diagrams

Core diagrams live under:

- `diagrams/core_architecture.*`
