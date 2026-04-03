# deterministic-mesh-planner

Deterministic pre-mesh planning engine for molded-part flow simulation with transparent engineering rules and reviewable outputs.

## Overview

`deterministic-mesh-planner` is a public-safe reference implementation for deterministic mesh planning in molded-part flow simulation workflows.

It is designed for engineers who want:
- repeatable mesh planning recommendations
- transparent rule logic instead of opaque heuristics
- reviewable text reports before solver setup
- a simple command-line workflow for early feasibility and standardization

This project is intentionally scoped as a **pre-mesh planning tool**, not a full meshing engine.

## Why this project exists

In many simulation workflows, mesh sizing is inconsistent across users, poorly documented, or embedded in tool-specific black boxes. That makes it difficult to audit decisions, standardize practice, or compare studies across teams.

This repository provides a narrow, deterministic layer that converts simple engineering inputs into:
- base mesh size recommendation
- local refinement size recommendation
- refinement radius recommendation
- rough cell count estimate
- pass / warn style planning feedback
- traceable rule explanations

## Engineering philosophy

- Same input -> same output
- No hidden AI decisions
- No silent geometry modification
- All formulas visible
- Outputs should be reviewable before downstream execution
- Human engineering judgment remains mandatory

## Public-safe scope

This repository is a public-facing reference implementation. It demonstrates deterministic engineering methodology and reviewable rule outputs, while intentionally excluding confidential production assets, proprietary industrial thresholds, customer-specific data, and internal deployment logic.

See [`docs/confidentiality-note.md`](docs/confidentiality-note.md).

## Current feature set

- JSON input-driven workflow
- input validation
- deterministic rule-based base mesh sizing
- refinement size calculation
- refinement radius calculation
- bounding-box-based cell count estimation
- console report generation
- optional JSON report export
- unit tests for core logic

## What this tool is

This tool is intended for:
- pre-mesh planning
- engineering rule documentation
- internal standardization pilots
- simulation workflow prototyping
- educational / reference use

## What this tool is not

This tool is **not**:
- a full mesher
- a STEP parser
- an STL repair utility
- a solver replacement
- a direct substitute for final simulation sign-off

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── pyproject.toml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── ROADMAP.md
├── docs/
├── examples/
├── src/
└── tests/
```

## Installation

### Option 1: run directly

```bash
python -m deterministic_mesh_planner.cli examples/housing_sample.json
```

### Option 2: editable install

```bash
pip install -e .
```

Then:

```bash
deterministic-mesh-planner examples/housing_sample.json
```

## Example input

```json
{
  "part_name": "Housing Sample",
  "length_mm": 120.0,
  "width_mm": 80.0,
  "height_mm": 35.0,
  "nominal_thickness_mm": 3.0,
  "min_thickness_mm": 1.2,
  "median_thickness_mm": 3.0,
  "smallest_feature_mm": 1.5,
  "target_cells_through_thickness": 6,
  "process_type": "injection_molding"
}
```

## Example usage

```bash
python -m deterministic_mesh_planner.cli examples/housing_sample.json
```

Export JSON report:

```bash
python -m deterministic_mesh_planner.cli examples/housing_sample.json --json-out report.json
```

## Example output

```text
========================================================================
DETERMINISTIC MESH PLANNER REPORT
========================================================================
Part Name                    : Housing Sample
Process Type                 : injection_molding
Bounding Box (mm)            : 120.0 x 80.0 x 35.0
Nominal Thickness (mm)       : 3.0
Minimum Thickness (mm)       : 1.2
Median Thickness (mm)        : 3.0
Smallest Feature (mm)        : 1.5
Cells Through Thickness      : 6
------------------------------------------------------------------------
CALCULATION DETAILS
Primary Target Size (mm)     : 0.5
Median Thickness Limit (mm)  : 0.375
Minimum Thickness Limit (mm) : 0.3
Feature Size Limit (mm)      : 0.5
Selected Control Limit (mm)  : 0.3
------------------------------------------------------------------------
RECOMMENDED OUTPUT
Base Mesh Size (mm)          : 0.3
Refinement Size (mm)         : 0.12
Refinement Radius (mm)       : 12.0
Estimated Cell Count         : 12444444
------------------------------------------------------------------------
Assessment                   : WARN: Estimated cell count is very high; check computational feasibility.
========================================================================
```

## Rule logic used in this public version

### Base mesh size
The public reference implementation uses a conservative deterministic rule set:

- `primary_target = nominal_thickness / target_cells_through_thickness`
- `median_limit = median_thickness / 8`
- `min_limit = min_thickness / 4`
- `feature_limit = smallest_feature / 3`
- `selected_limit = min(median_limit, min_limit, feature_limit)`
- `base_mesh_size = min(primary_target, selected_limit)`

A practical lower clamp is then applied to avoid nonphysical output in this simplified public version.

### Refinement size

- `refinement_size = base_mesh_size / 2.5`

### Refinement radius

- `refinement_radius = nominal_thickness * 4`

### Estimated cell count

- `estimated_cell_count = bounding_box_volume / base_mesh_size^3`

This is only a planning estimate and is intentionally approximate.

## Limitations

- no direct CAD / STEP interpretation
- no geometry topology interrogation
- no automatic gate detection
- no snappyHexMesh dictionary generation in this public version
- no cooling / warpage specific meshing rules
- no production solver integration

## Roadmap

See [`ROADMAP.md`](ROADMAP.md).

## Documentation

- [Architecture](docs/architecture.md)
- [Engineering Scope](docs/engineering-scope.md)
- [Sample Report](docs/sample-report.md)
- [Confidentiality Note](docs/confidentiality-note.md)

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Security

See [`SECURITY.md`](SECURITY.md).

## License

MIT License. See [`LICENSE`](LICENSE).
