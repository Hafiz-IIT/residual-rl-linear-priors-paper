# Residual Control with Linear Priors: Synthetic Scalar-Control Study

**Status: research manuscript in preparation; not submitted or published.**

This repository contains a manuscript and protocol for a synthetic scalar-control experiment comparing nominal linear feedback with a bounded tabular Q-learning residual.

## Files
- `paper/main.tex` — manuscript source
- `paper/EXPERIMENT_PROTOCOL.md` — executed ten-seed protocol and limitations
- `paper/claims.md` — claim ledger
- `paper/reproducibility.md` — commands and archived experiment
- `results/manifest.json` — experiment metadata and evidence boundary

## Executed result

The companion implementation completed a ten-seed paired evaluation on a fixed five-point disturbance grid within the training envelope. The learned residual had lower cost in 10/10 seeds; mean paired cost difference was −0.00868466, with a 95% Student-t interval [−0.00946875, −0.00790057]. See [CI run 51772292367](https://github.com/Hafiz-IIT/residual-rl-linear-priors/actions/runs/51772292367).

## Build

Requires LaTeX with geometry, AMS math, booktabs and hyperref packages.

    make pdf
    make clean

## Evidence boundary

One synthetic scalar plant and one fixed training configuration are evaluated. The disturbance grid is in-envelope, not OOD. The result does not establish stability, generalization to other plants, physical-system validity, robotics performance or a safety guarantee. The tabular Q-learning implementation is not deep RL.

Companion code: https://github.com/Hafiz-IIT/residual-rl-linear-priors
