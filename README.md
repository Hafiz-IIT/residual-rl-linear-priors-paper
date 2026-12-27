# Residual Control with Linear Priors: Synthetic Scalar-Control Study

**Status: research manuscript in preparation; not submitted or published.**

This repository contains a manuscript and protocol for a synthetic scalar-control experiment comparing nominal linear feedback with a bounded tabular Q-learning residual.

## Files
- `paper/main.tex` — manuscript source
- `paper/EXPERIMENT_PROTOCOL.md` — executed paired protocols and limitations
- `paper/claims.md` — claim ledger
- `paper/reproducibility.md` — commands and archived experiments
- `results/manifest.json` — experiment metadata and evidence boundary

## Completed results

**Primary in-envelope evaluation:** the learned residual had lower cost in 10/10 seeds; mean paired cost difference was −0.00868466, with a 95% Student-t interval [−0.00946875, −0.00790057]. [CI run 51772292367](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/51772292367).

**Held-out plant/initial-state evaluation:** policies trained at plant decay 0.9 were evaluated without retraining at held-out coefficients 0.82, 0.94 and 0.98, and initial states outside the training interval. Mean costs for nominal/fixed/learned were 0.01123/0.01013/0.00690, 0.01671/0.01432/0.00734, and 0.01927/0.01633/0.00813, respectively. Learned-minus-nominal paired cost differences were −0.00433, −0.00937 and −0.01114, with 95% Student-t intervals below zero. [CI run 52157084666](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/52157084666).

## Build

Requires LaTeX with geometry, AMS math, booktabs and hyperref packages.

    make pdf
    make clean

## Evidence boundary

Both studies use a synthetic scalar plant family. The held-out evaluation changes plant decay and initial-state support but keeps disturbances in the training envelope. It does not establish generalization to arbitrary plants or unseen disturbance magnitudes, stability, physical-system validity, robotics performance or a safety guarantee. The tabular Q-learning implementation is not deep RL.

Companion code: https://github.com/Hafiz-IIT/residual-rl-linear-priors


## Common external cost metric

The held-out study also reports J_common = sum(x_t^2 + 0.1*u_t^2), the same post-hoc quadratic cost formula used in the companion LQR manuscript. At held-out plant decays 0.82/0.94/0.98, nominal/fixed/learned mean common costs were 2.4631/2.4274/2.2555, 2.8020/2.6859/2.2905, and 2.9602/2.8106/2.3389. This is a shared metric, not a direct head-to-head result: the plant/condition grids and total-action limits differ.
