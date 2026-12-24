# Experiment protocol — residual reinforcement learning with linear priors

## Claim under test
A trained bounded residual policy may improve finite-horizon performance over a matched nominal controller under controlled model mismatch. This is a hypothesis, not a current result.

## Implemented baseline
The companion code includes:
1. A nominal-only controller.
2. A fixed deterministic residual controller.
3. A tabular Q-learning residual policy trained on a synthetic scalar plant.

The tabular learner is a code-level baseline only. The preregistered evaluation described below has not been executed.

## Required evaluation
1. Fix the plant, nominal gain, action limits, state discretization, training episodes, horizon, learning rate, discount, exploration schedule and seeds before test evaluation.
2. Train one policy per declared training seed.
3. Evaluate on a held-out disturbance grid and held-out initial conditions.
4. Compare nominal-only and learned-residual policies on identical conditions.
5. Retain negative and neutral results; do not tune on the held-out evaluation set.

## Required controls
Same initial states, disturbance traces, action limits, episode horizons and evaluation conditions across policies. Hyperparameters must be selected on validation conditions, not test conditions.

## Metrics
Per seed and per disturbance: cumulative cost, mean stage cost, final absolute state, peak absolute state, residual-action saturation fraction, and state-boundary hit fraction. Report the distribution across training seeds and preserve raw trajectories.

## Current evidence
The tabular Q-learning implementation and seed-reproducibility tests exist in the companion repository. The multi-seed held-out comparative experiment has not been run. No robotic experiment, real-world deployment, or safety guarantee is claimed.
