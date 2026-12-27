# Claims Ledger

| Claim | Status | Boundary |
|---|---|---|
| A residual can be composed with a nominal linear baseline | Implemented | Scalar simulation |
| A bounded fixed residual controller is implemented | Demonstrated in code | Deterministic heuristic |
| A tabular Q-learning residual policy is implemented | Demonstrated in code | Small synthetic scalar plant and finite action/state spaces |
| Training is reproducible for a fixed seed/configuration | Covered by tests | Does not establish external validity |
| Learned policy reduces cost on the fixed five-point evaluation grid | Demonstrated in ten-seed synthetic experiment | In-envelope disturbance values; one plant/configuration |
| Mean paired cost difference is negative with 95% t interval below zero | Demonstrated in ten-seed synthetic experiment | Interval describes training-seed variation only |
| The method generalizes to OOD disturbances or other plant families | Not established | No such experiment in this result |
| The method is safe for real systems | Not established | No formal guarantee or hardware validation |
| Peer-reviewed/published | No | Manuscript in preparation |
| Learned residual reduces mean cost on three held-out plant-decay coefficients and initial states outside training support | Reproduced synthetic result | Three fixed coefficients, four fixed initial states, in-envelope disturbances only |
| Learned residual generalizes to arbitrary plant families or unseen disturbance magnitudes | Not established | No broad parameter distribution or OOD-disturbance sweep |
| Held-out residual evaluation reports the same external quadratic cost formula as the companion LQR study | Demonstrated in code and CI | Post-hoc metric; distinct plant/condition grids and different total-action limits; not a direct head-to-head comparison |
