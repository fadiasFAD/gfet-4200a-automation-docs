# Synthetic demonstration

This illustration was newly generated on 7 December 2026 from two analytical parabolas. It contains no measured device data, private configuration, unpublished experimental result or instrument identifier. The [CSV](../assets/synthetic-transfer.csv) is a new synthetic dataset; the [figure](../assets/synthetic-transfer.png) visualizes the same rows.

For each direction, ID = 1e-6 A + (1e-5 A/V²) × (VG − V0)². The forward vertex is V0 = 0.10 V and the reverse vertex is V0 = 0.15 V. The gate grid has 29 values from −0.70 to +0.70 V, inclusive, at 0.05 V spacing. The forward list is followed by its reverse, retaining the repeated +0.70 V turnaround: 58 rows total. These values illustrate a method and are not proposed instrument operating settings.

![Synthetic transfer and acquisition order](../assets/synthetic-transfer.png)

The private exploratory helper was called on this new dataset. Trajectory tolerance was 0.003 V; the fit half-window was 3; edge margin was 0.05 V; relative-current offsets were ±0.10 V; slope windows were 0.05–0.25 V from the minimum; curvature radius was 0.15 V. Synthetic gate current was zero. CSV columns give point index, direction, gate voltage in volts and drain current in amperes; no physical sample timestamps are assigned.

| Quantity | Analytic target | Computed result, rounded |
| --- | --- | --- |
| Trajectory | Complete triangular list | Complete triangular list |
| Directions | 2 × 29 points | 2 × 29 points |
| Forward minimum voltage | 0.10 V | 0.100000 V |
| Reverse minimum voltage | 0.15 V | 0.150000 V |
| Reverse minus forward minimum | 0.05 V | 0.050000 V |
| Minimum current in each direction | 1 microampere | 1.000000 microampere |
| Curvature in each direction | 20 microamperes/V² | 20.000000 microamperes/V² |

Numerical assertions passed for the vertex values and shift within 1e-12 V, minimum currents within 1e-12 A, and curvature within 1e-10 A/V². Floating-point error on a noiseless exact parabola is not experimental uncertainty. The imposed separation is illustrative and does not demonstrate physical hysteresis or the performance of a real GFET.

The CSV and equation allow the illustration to be independently reconstructed. The private implementation and the private generation/validation scripts are not distributed. No screenshots of private notebooks or terminal sessions are included, because they could reveal research data, paths or instrument settings.
