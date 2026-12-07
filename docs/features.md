# Features and research workflows

The framework supports programmable characterization and comparative analysis of GFET measurements. The table summarizes implemented capabilities and available offline evidence as of 7 December 2026. Detailed results and the author-confirmed configuration context are recorded in the [validation report](validation.md).

| Capability | Status | Evidence scope and limitation |
| --- | --- | --- |
| Forward, forward–reverse and alternating-extremes gate lists | Implemented; partial offline coverage | Forward–reverse ordering and duplicate turnaround pass; alternating-extremes generation was inspected but has no dedicated passing case in the selected suite |
| Explicit, repeated-pattern and repeated-block protocols | Implemented; configuration expansion tested | Protocol configurations expand into executable steps; campaign-size expectations reflect earlier configurations (see validation report) |
| Per-step drain voltage and global fallback | Implemented; fake-instrument tests pass | Sweep and reset overrides remain local; no physical voltage accuracy established |
| Transfer acquisition on gate, drain and source channels | Implemented; partial fake-instrument coverage | Six numerical variables and configurable acquisition settings; live operation not rerun |
| Constant-bias reset time series | Implemented; partial fake-instrument coverage | Override path exercised; reset effectiveness and physical timing unvalidated |
| Instrument reset between steps | Implemented; fake-instrument comparison passes | Reset/no-reset command sequences compared; not a claim of gate-pulse conditioning |
| CSV output and merged settings capture | Implemented; partial offline coverage | Output tables and bias metadata exercised in override cases; full-campaign assertions were not reached in the two configuration-mismatch cases |
| Sampled and local quadratic current minima | Implemented; synthetic checks pass | Known positive-current parabola; signed-current convention in core helper |
| Branch-separated fit-window and drain-bias diagnostics | Implemented offline notebooks; experimental interpretation | Code inspected; notebooks not newly executed in this review; absolute-current fitting differs from signed minima |
| Trajectory identification and incomplete-input flags | Implemented; synthetic checks pass | Triangular and interleaved opposite lists recognized without sorting away acquisition order |
| Relative current, transconductance, asymmetry, curvature and gate-current descriptors | Implemented exploratory helper; partial synthetic coverage | Exact-parabola curvature and coverage protections tested; no universal sensing feature validated |
| Common-support alignment and dispersion comparison | Implemented exploratory analysis | Interpolation limited to supported domains; reduced dispersion is not guaranteed |
| Drift and chronological/provenance summaries | Implemented exploratory analysis | Inspection and earlier execution records; no newly reproduced experimental study |

## Numerical and interpretation details

The core local quadratic minimum uses a sampled minimum and nearby voltage points. With half-window h it requires at least 2h+3 distinct voltages in the input; the typical local fit uses 2h+1 points. Near an endpoint the window can shift or extend. Non-convex or numerically degenerate fits return an unavailable estimate, with an optional sampled-minimum fallback; accepted vertices are clipped to the local interval. The implementation uses a numerical near-zero curvature check, so very shallow curves can trigger fallback. No fitted-voltage uncertainty is provided.

The exploratory helper removes invalid voltage/current pairs and averages duplicate voltages within an isolated direction, with diagnostics. Edge minima suppress relative features. Unsupported offsets produce missing values rather than extrapolated currents. Quality flags accompany the features for scientific review.

For triangular trajectories, paired branch comparisons use the original shared gate-voltage domain. Interleaved opposite lists represent sublists mixed in time; their differences are labelled as list-response differences, not conventional sweep hysteresis. Alternating an applied voltage list is not evidence that instrument pulse mode was used.

## Scope for research interpretation

The framework provides electrical measurements and descriptive analysis. Chemical discrimination, device-independent calibration and physical effects of reset or opposite-list strategies require controlled experiments. Relevant limits of the offline evidence, timing estimates and hardware coverage are described in the [validation report](validation.md).
