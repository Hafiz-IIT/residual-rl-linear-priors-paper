# Method

The companion code currently contains two scalar-control paths:

1. A nominal linear feedback controller with a fixed bounded nonlinear residual.
2. A tabular Q-learning policy that selects a bounded additive residual while the nominal controller remains active.

The tabular learner uses a finite discretized state space, a finite residual-action set, fixed episode/horizon configuration, seeded exploration and a synthetic perturbed scalar plant. This is a small RL baseline, not deep RL, robotics, or a general control method.

The next research step is a preregistered, multi-seed matched comparison on held-out disturbances and model parameters. The current code-level implementation does not itself establish an empirical performance advantage.
