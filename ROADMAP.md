# Research roadmap

## Completed
- [x] Define the scalar plant, nominal controller, fixed residual and tabular Q-learning residual.
- [x] Execute the ten-seed paired in-envelope evaluation and preserve seed-level evidence.
- [x] Execute the held-out plant-decay and initial-state-support evaluation without retraining.
- [x] Report the common post-hoc quadratic cost used in the companion LQR study, while documenting different plants and actuator limits.
- [x] Add claims ledger, experiment protocol, reproducibility notes and limitations.
- [x] Compile the manuscript in GitHub Actions.

## Remaining before submission
1. Independently reproduce the archived experiments from a clean clone and compare outputs byte-for-byte or within declared numerical tolerances.
2. Add broader plant families and a predeclared OOD-disturbance sweep; retain all unfavorable seeds and conditions.
3. Add ablations for state discretization, residual bound, reward penalty and training budget, using separate validation and test grids.
4. Add stability/constraint diagnostics with explicit non-inferiority criteria for peak state, saturation and boundary hits.
5. Review the manuscript's statistical design, multiple-comparison risks and external-validity claims with an independent control/RL researcher.

## Evidence boundary
The current evidence is a bounded synthetic scalar-control result. It is not deep RL, hardware validation, a stability proof, robotics evidence or a safety guarantee. Do not describe the manuscript as submitted or published until that occurs.