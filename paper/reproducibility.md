# Reproducibility

Canonical implementation: https://github.com/Hafiz-IIT/residual-rl-linear-priors

From a clone of the companion repository:

```bash
python -m unittest discover -s tests -v
python demo.py
python run_multi_seed_experiment.py
```

The archived ten-seed output is attached to [CI run 51772292367](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/51772292367). It evaluates the learned tabular residual and nominal-only controller on the same fixed five-point in-envelope disturbance grid. The mean paired cost difference is −0.00868466 (95% Student-t interval [−0.00946875, −0.00790057]); 10/10 seeds favor the learned residual.

The result is specific to the declared synthetic scalar plant and training configuration. The disturbance grid is not OOD. It does not establish stability, physical-system validity or robotics performance.


## Held-out plant and initial-state evaluation

Run:

```bash
python evaluate_heldout_plants.py
```

The runner writes `results/heldout_plant_evaluation.json`. It trains on plant decay 0.9 and initial-state support `[-1,1]`, then evaluates three held-out decay coefficients and four initial states outside the training support, using five in-envelope disturbance values and a 60-step horizon. It compares nominal-only, fixed residual and learned tabular residual policies. Archived artifact: [CI run 52157084666](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/52157084666).


## Shared external cost metric

The held-out runner reports both its native residual-regularized rollout cost and J_common = sum(x_t^2 + 0.1*u_t^2), using the actually applied nominal-plus-residual input. This matches the external cost formula in the companion LQR manuscript, but the experiments use different plant/condition grids and action limits. Do not pool the results or describe them as a direct controller comparison. The shared metric is generated in [CI run 52159671831](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/52159671831).
