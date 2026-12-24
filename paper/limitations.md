# Limitations

The current implementation is limited to a synthetic scalar plant. It includes a fixed deterministic residual and a small tabular Q-learning residual policy, but not deep RL, realistic robotics, hardware integration, or a formal safety controller. The tabular state discretization and finite residual-action set limit representational capacity.

The preregistered multi-seed, held-out disturbance comparison has not been run. Therefore no statistically supported performance advantage, robustness claim, or sample-efficiency claim is established. Action clipping and bounded residual actions do not prove closed-loop stability or safety.
