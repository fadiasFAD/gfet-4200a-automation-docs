# Architecture and data workflow

The implementation combines a Python package, command-line acquisition entry points, offline notebooks and analysis helpers. NumPy and pandas support numerical analysis and tabular records, PyVISA provides instrument communications, and PyYAML loads experimental settings. Package metadata declares Python >=3.10 and <3.14; the recorded offline checks used Python 3.13.7.

```mermaid
flowchart TD
    A[Private default and protocol settings] --> B[Merge settings and expand sequence]
    B --> C[Protocol runner]
    C --> D[Acquisition configuration]
    D --> E[KXCI driver]
    E --> F[PyVISA communications]
    F --> G[Keithley 4200A]
    G --> F
    E --> C
    C --> H[Private experiment records]
    H --> I[Offline branch and trajectory checks]
    I --> J[Features and exploratory comparisons]
```

## Acquisition layers

The sweep generator builds forward, forward–reverse and alternating-extremes voltage lists. Forward–reverse lists retain both copies of the turnaround voltage. The alternating-extremes generator visits low/high values inward. Imported offline records can instead contain full ascending/descending lists interleaved in time; trajectory checks distinguish the two patterns.

The protocol layer accepts an explicit step list, a repeated pattern, or a sequence of repeated blocks. Supported step types are a transfer sweep and a constant-bias reset measurement. Per-step drain-bias overrides fall back to the global setting. Instrument reinitialization between steps is configurable and is distinct from a measured gate-reset step.

Acquisition maps gate, drain and source to three channels. It programs gate lists or constant voltages, drain/source bias, compliance settings, ranges, integration settings and timing controls, then requests measurement and reads six variables. The driver implements KXCI commands, completion polling and indexed numerical reads through a PyVISA communications wrapper. The documented connection workflow uses Ethernet.

## Records and timing

| Private artifact | Role and limits |
| --- | --- |
| Saved merged configuration | Captures the combined settings used for an experiment |
| Sweep point table | Gate/drain/source voltage and current, point index, step labels and acquisition metadata |
| Sweep summary | Per-sweep minima, settings, point count and duration fields |
| Reset point table and summary | Constant-bias samples and summary statistics when such steps are present |
| Offline analysis tables | Directional features, quality flags, alignment comparisons and provenance diagnostics |

Voltages are expressed in volts, currents in amperes and time fields in seconds unless a plot explicitly converts units. Sweep point timestamps are estimated by distributing host-observed duration across the points; they are not instrument timestamps. Reset sample times are nominal programmed times. Expected durations omit parts of instrument and communication overhead and are not calibrated timing predictions.

Records are accumulated and written at the end of protocol execution. Empty data categories do not necessarily create a point-data file. Saved settings and acquisition metadata preserve the context needed to interpret and compare completed experiments.

## Offline analysis

Acquisition-time summary minima can use the entire sweep. They must not be interpreted as separately resolved forward/reverse Dirac voltages. Later notebook workflows isolate branches and examine fit-window dependence, alignment, drain-bias comparisons and current-limit proximity.

The later exploratory helper verifies point order against expected triangular or interleaved opposite-list trajectories before assigning directions. It computes signed-current minima, relative-voltage features and directional comparisons. Separate drain-bias notebooks fit minima of |ID| and retain signed currents for subsequent comparisons. These conventions are intentionally distinguished; a minimum of signed ID is not generally a charge-neutrality point under negative-current polarity.

```mermaid
flowchart LR
    A[Private records] --> B[Preserve acquisition order]
    B --> C{Expected trajectory complete?}
    C -->|Yes| D[Separate directions]
    C -->|No| E[Flag unknown and omit directional features]
    D --> F[Minimum and fit diagnostics]
    F --> G[Coverage checks]
    G --> H[Supported features and comparisons]
```

Import helpers reconcile processed tables with original spreadsheet values and recover chronological metadata in the supported import workflows. These records support comparison of measurement order, processing provenance and derived features.
