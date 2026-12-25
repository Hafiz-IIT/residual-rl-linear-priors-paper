# Abstract

This manuscript evaluates a bounded tabular Q-learning residual around a transparent nominal controller on a synthetic scalar plant. Across ten independent training seeds, the learned residual achieved lower cumulative cost than the nominal-only baseline on a fixed five-point disturbance grid: mean cost decreased from 0.0133831 to 0.00469845, a mean relative reduction of 64.89%. The paired mean cost difference was -0.00868466 with a 95% Student-t interval of [-0.00946875, -0.00790057], and the learned policy won in all ten seeds. The grid lies within the disturbance envelope sampled during training, so this is not an OOD test. The result does not establish general control superiority, physical validity, formal safety, or robotics deployment.

**Status:** one bounded synthetic experiment completed; broader plant families, disturbance shifts, independent reproduction and physical validation remain outstanding.
