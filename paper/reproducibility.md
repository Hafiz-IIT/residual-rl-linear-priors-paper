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
