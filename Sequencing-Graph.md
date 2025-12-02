# Sequencing Graph Model

The **Sequencing Graph** chooses *when* each liquidity event executes.

## Key Ideas

- **Nodes**: liquidity events (income, obligations, transfers).
- **Edges**: timing dependencies (e.g., disbursement before repayment).
- **Weights**: value × timing cost (distance from ideal time, priority, etc.).

## Formalization (v1)

- Set of accounts \( A \)
- Set of events \( E \)
- Time periods \( T = \{0, 1, \dots, T_{max}\} \)
- Binary decision variables \( z_{e,t} \) indicating execution of event \( e \) at time \( t \).

Constraints:
- Each event executes exactly once.
- Execution must stay within its allowed time window.
- Account balances must stay above a minimum liquidity level.
- Optional dependencies (event j cannot execute before event i).

Objective:
- Minimize total timing cost, based on deviation from ideal execution times and priorities.

## Reference Files

- `src/models/sequencing-graph/sequencing_graph_v1.md`
- `src/models/sequencing-graph/sequencing_graph_template.md`
