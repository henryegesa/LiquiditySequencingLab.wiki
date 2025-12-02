# LSI Simulations

Simulations test how LSI behaves under realistic corridor and timing scenarios.

## Structure

- `scenarios/` — corridor and timing setups.
- `runners/` — code or pseudo-code for executing scenarios.
- `results/` — metrics and plots.

## Example Scenario

**Baseline US → KE Remittance**

- Corridor: US → Kenya
- Users: migrant workers sending salary-linked remittances
- Experiments:
  - Without sequencing (traditional processing)
  - With LSI sequencing
- Metrics:
  - liquidity usage
  - timing mismatch
  - settlement delays

## Reference Files

- `src/simulations/lsi_simulations_overview.md`
- `src/simulations/scenarios/baseline_us_to_ke_remittance.md`
- `src/simulations/runners/python_runner_notes.md`
