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


## Supplementary held-out plant and initial-state evaluation

The companion runner `evaluate_heldout_plants.py` trains each tabular policy only on the nominal plant coefficient 0.9 and initial states sampled from `[-1,1]`. It evaluates without retraining on held-out coefficients 0.82, 0.94 and 0.98; initial states `[-1.4,-1.2,1.2,1.4]`; disturbances `[-0.12,-0.06,0,0.06,0.12]`; and a 60-step horizon. The three matched controllers are nominal-only, fixed cubic residual (weight 0.1, bound 0.25), and learned tabular residual. Each seed/plant coefficient has 60 matched conditions.

Across ten training seeds, mean costs (nominal / fixed / learned) were 0.01123 / 0.01013 / 0.00690 at 0.82; 0.01671 / 0.01432 / 0.00734 at 0.94; and 0.01927 / 0.01633 / 0.00813 at 0.98. Paired learned-minus-nominal cost differences were -0.00433, -0.00937 and -0.01114, with all three 95% Student-t intervals below zero. The learned residual also outperformed the fixed residual on all three coefficients.

Archived artifact: [CI run 52157084666](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/52157084666). This is a bounded transfer result for three fixed coefficients and four fixed initial states. Disturbances remain in the training envelope; no arbitrary plant-family or OOD-disturbance generalization is claimed.


## Shared external quadratic cost

For comparison with the companion LQR/fixed-residual study, the held-out evaluation also reports the post-hoc metric J_common = sum(x_t^2 + 0.1*u_t^2), where u_t is the actually applied nominal-plus-residual input. Mean costs (nominal/fixed/learned) were 2.4631/2.4274/2.2555 at plant decay 0.82; 2.8020/2.6859/2.2905 at 0.94; and 2.9602/2.8106/2.3389 at 0.98. Learned-minus-nominal paired differences were -0.2076, -0.5115 and -0.6213, with 95% Student-t intervals [-0.2380,-0.1773], [-0.5613,-0.4617] and [-0.6823,-0.5604].

This metric is post hoc; the tabular policy was trained with residual regularization, not J_common. The two studies use different plant/condition grids and are not pooled. The residual-RL total input can reach 1.25, whereas the LQR companion caps total action at 1.0; the metric is shared but actuator limits differ.
