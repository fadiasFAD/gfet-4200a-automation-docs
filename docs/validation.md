# Validation evidence

This technical reference records selected offline checks and previously documented notebook execution. Its purpose is to describe the engineering evidence supporting the research workflows. It is not a software certification or a comprehensive validation publication. No live instrument script or experimental notebook was executed for this documentation release. The recorded offline checks used private source files read-only, with output outside the source repository and network connections blocked in the test process.

The final editorial preparation of documentation v1.0.0 did not rerun software tests or the synthetic demonstration. Results below are preserved from the completed checks.

## Completed offline checks — 7 December 2026

Environment: Python 3.13.7, NumPy 2.4.3, pandas 3.0.1, pytest 9.0.2 and PyYAML 6.0.3 on Windows. The two selected test modules contain **15 collected cases: 13 passed, 2 failed, 0 skipped**. The complete selected suite did not pass. The acquisition connection script was excluded from collection.

| Group | Result | Scope |
| --- | --- | --- |
| Protocol/configuration cases | 10 passed; 2 failed | Local bias overrides for sweeps and resets, reset/no-reset configuration equivalence, forward–reverse point order and protocol expansion |
| Exploratory-analysis cases | 3 passed | Trajectory recognition, known-parabola features, coverage restrictions and opposite-list interpretation |
| Additional synthetic demonstration | Completed with numerical assertions | One new 58-point triangular sweep; results below and in the demonstration page; separate from the 15 test cases |

The two failing campaign cases expect **21 and 140 steps**, whereas the configurations currently expand to **9 and 45 steps**, respectively. The author confirms that the campaign configurations were intentionally modified during scientific research activities, while the tests retained fixed expectations associated with earlier configurations. Both cases stop at the initial length assertion: later full-campaign acquisition, command-count and output assertions were **not reached**. The reported outcomes remain two failures; the downstream assertions remain unverified.

Passing synthetic tests confirm two 29-point directions for a triangular trajectory, preserve the duplicated turnaround point, recognize a full interleaved opposite list, and flag an incomplete list. They recover a known 0.1 V signed-current minimum, 1 microampere minimum current and 20 microamperes per volt squared curvature. An offset outside the measured domain remains missing; edge minima suppress relative features. The opposite-list case leaves conventional hysteresis undefined.

The existing [synthetic demonstration](synthetic-demonstration.md) recovers branch minima of 0.100000 V and 0.150000 V, with reverse-minus-forward shift 0.050000 V. Both fitted vertex errors are below 1e-12 V for the exact analytic input. This numerical agreement on noiseless synthetic data is not a physical accuracy, resolution or uncertainty claim.

## Previously documented execution — inspected, not rerun

An existing private execution record reports four completed exploratory notebooks, totaling **73 non-empty executed code cells and zero recorded execution errors**. The corresponding stored notebooks were inspected for structure and stored error outputs. These records describe the earlier execution, which was not repeated for this release. Experimental datasets and unpublished findings remain private.

## Coverage boundaries

- The fake instrument returns deterministic arrays. It does not exercise PyVISA transport, the real KXCI driver, instrument firmware, settling, synchronization or electrical compliance behavior.
- Driver polling and indexed read logic are implemented but lack demonstrated coverage in the selected tests. A nominal polling timeout is not a validated bound for every response path.
- Current-limit proximity diagnostics compare recorded numerical currents with configured limits; they are not instrument status flags and cannot certify absence of transient events.
- Exact-parabola checks do not establish robustness to noise, multiple minima, shallow curvature, non-finite data in all paths, negative-current conventions or arbitrary trajectories.
- Host durations and interpolated/nominal sample times do not establish actual point-by-point timing.
- Repeated sweeps are technical repetitions. They do not establish independent device replication, analytical sensitivity, selectivity, classification performance or causal chemical effects.

The documentation release contains technical reference material and synthetic assets. The supporting implementation references, recorded test output and repository-integrity checks are retained separately in private review evidence.
