# Experiment protocol — residual reinforcement learning with linear priors

## Claim under test
A bounded tabular residual policy may reduce finite-horizon cost relative to a matched nominal controller on a declared synthetic scalar plant.

## Implemented methods
1. Nominal-only controller.
2. Fixed deterministic residual controller.
3. Tabular Q-learning residual policy trained on a synthetic scalar plant.

## Executed ten-seed experiment
- Ten independent training seeds (0–9).
- Default RLConfig: 2,500 training episodes, 60-step horizon, 81 state bins, five bounded residual actions.
- Initial state: 0.8.
- Training disturbances: independently sampled uniformly from [-0.12, 0.12] per episode.
- Evaluation disturbances: fixed grid [-0.12, -0.06, 0, 0.06, 0.12].
- Evaluation horizon: 60 steps.
- Both policies receive the same initial state, disturbance value, horizon and cost definition.
- The evaluation grid is within the training disturbance envelope. It is not an OOD test.

## Primary metric
Per-seed mean cumulative cost difference between learned residual and nominal-only baseline. Negative values favor the learned policy. Report the sample standard deviation and two-sided 95% Student-t interval across training seeds.

## Executed result
Across ten seeds, mean nominal cost was 0.0133831; mean learned cost was 0.00469845. Mean paired difference was -0.00868466, with 95% t interval [-0.00946875, -0.00790057]. The learned policy had lower cost in 10/10 seeds; mean relative cost change was -64.89%.

## Limitations
One synthetic scalar plant and one fixed training configuration are evaluated. The disturbance grid lies inside the training envelope. No OOD shift, multiple plant families, hardware, robotics, formal stability proof or real-world safety validation is included. The t interval quantifies variation across the selected training seeds only.
