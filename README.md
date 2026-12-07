# GFET 4200A Automation

**Technical documentation · v1.0.0**

A Python framework for electrical characterization of graphene field-effect transistors (GFETs) using the Keithley 4200A and its KXCI interface. It combines instrument control, automated experimental protocols, electrical parameter extraction and comparative offline analysis. Saved run settings, acquisition order, protocol labels and measurement summaries support experimental traceability and scientific review.

**Felipe de Assis Dias** · University of Granada (UGR), Spain · 2026  
[ORCID 0000-0002-8001-3404](https://orcid.org/0000-0002-8001-3404)

## What the software supports

| Research task | Implemented capability |
| --- | --- |
| Characterize GFET transfer response | Configure gate-voltage lists and acquire gate, drain and source voltages and currents with programmable bias, current limits, ranges and timing settings. |
| Automate experimental sequences | Combine repeated sweeps, constant-bias reset measurements and per-step drain-bias changes in explicit protocols or repeated blocks. |
| Extract electrical descriptors | Determine sampled or locally fitted current minima and analyse branch-resolved minimum voltage, relative current, transconductance, curvature and gate-current descriptors. |
| Compare measurements and device history | Inspect directional differences, fit-window dependence, drain-bias response, aligned transfer curves and temporal drift. |
| Preserve experimental context | Save merged settings, ordered point records, protocol labels, acquisition metadata and summary tables for offline review. |

## Research at UGR

The framework has been used in GFET research activities at the University of Granada, including P20 experimental analysis and undergraduate research projects (TFGs). These activities include repeated transfer characterization, stability and solution-response analysis, and drain-bias protocol development. See [research applications](docs/applications.md) for the distinction between actual use and further applications.

## Synthetic demonstration

![Synthetic transfer curves and acquisition order](assets/synthetic-transfer.png)

Two analytical curves illustrate acquisition order and separate forward/reverse analysis. The [demonstration](docs/synthetic-demonstration.md) includes the equation, synthetic CSV and numerical results. The figure contains no experimental measurements.

## Technical reference

- [Architecture](docs/architecture.md) describes instrumentation, acquisition layers and experiment records.
- [Features](docs/features.md) presents implemented workflows and the scope of available checks.
- [Validation](docs/validation.md) records completed offline checks, configuration context and meaningful limitations. No live instrument checks were performed for this documentation release.
- [Research applications](docs/applications.md) describes P20 and TFG research use at UGR and opportunities for collaboration.

## Citation and access

Dias, Felipe de Assis (2026). *GFET 4200A Automation: Technical Documentation* (v1.0.0). University of Granada, Spain. [Citation metadata](CITATION.cff).

Documentation URL: [fadiasFAD/gfet-4200a-automation-docs](https://github.com/fadiasFAD/gfet-4200a-automation-docs).

**v1.0.0 identifies this documentation release, not the underlying software.** Cite it as a technical reference. The source code is maintained in a separate private repository; this documentation is not an open-source software release. Access requests for research, academic collaboration, evaluation or knowledge transfer are subject to applicable institutional authorization, intellectual property and confidentiality requirements. See the [access policy](ACCESS.md).
