# Research and academic applications

GFET 4200A Automation has been used in scientific research activities at the University of Granada. The applications below combine the implemented workflows with the author's confirmed research context. They distinguish actual use from opportunities for further research and collaboration.

## P20 research activities at UGR

The P20 work uses repeated GFET transfer measurements and comparative offline analysis to examine electrical response, stability and evolution across experimental sequences. Implemented workflows preserve acquisition order, separate sweep directions, extract current-minimum and gate-current descriptors, and compare aligned curve shapes and temporal drift. Import and provenance checks help relate processed records to original measurement files and chronological metadata.

These are actual research uses of the framework. This public reference describes the methods and tooling; experimental datasets, condition-level response values and unpublished findings remain private.

## Undergraduate research projects (TFGs)

The framework has also supported undergraduate research activities at UGR, including drain-bias protocol development and offline transfer-curve analysis. Per-step drain-bias changes and reference checkpoints support structured measurement sequences. Branch-resolved notebooks examine fit-window dependence, align curves to fitted minima, compare shape and polarity, and inspect current versus drain bias at fixed relative gate voltage.

Experimental configurations were intentionally adapted during these research activities. As explained in the [validation report](validation.md), two campaign tests retained expectations from earlier configurations. Student identities and project-specific unpublished results are outside the scope of this reference.

## Measurement and interpretation

Repeated gate sweeps provide curves for inspecting current minima, forward/reverse differences and evolution during a measurement sequence. Preserving acquisition order and the duplicated turnaround maintains the distinction between the two directions. Constant-bias steps allow response acquisition during a configured reset condition; any physical benefit of that condition requires a separate experimental comparison.

Curve alignment supports comparative analysis, with a specific interpretation: fixed gate voltage relative to a fitted minimum is not fixed absolute gate voltage or gate-to-drain potential. Current divided by nominal drain voltage is a proportionality diagnostic, rather than a differential-conductance measurement.

Solution-response and stability comparisons can be influenced by measurement history, time, cleaning, solvent composition and device identity. Repeated sweeps are technical repetitions; independent devices and sample preparations are needed for broader sensing conclusions.

## Further research and collaboration

Prospective applications include adapting automated protocols to new GFET studies, comparing electrical descriptors under controlled exposure conditions, and sharing analysis conventions for collaborative review. These are opportunities for further work rather than established deployments.

The documentation provides a common technical reference for academic collaboration, research evaluation and knowledge transfer. Evaluation or adaptation of the private implementation follows the [access policy](../ACCESS.md). Controlled multi-device studies, reference measurements and uncertainty analysis would support stronger conclusions about sensing performance or protocol effects.
