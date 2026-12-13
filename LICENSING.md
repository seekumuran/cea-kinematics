# Licensing

This repository contains material under different terms. They are **not** interchangeable, and the Apache-2.0 licence
does **not** extend to the hardware directory.

| Path | Content | Licence |
| :--- | :--- | :--- |
| `software/` (except as noted below) | Original CEA-Kinematics software: robotics core, gateway, recording, geometry, analysis, Studio server and UI, tests, scripts, documentation | **Apache License 2.0**: see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) |
| `software/tests/**/fixtures/` | Test fixtures (an OGEN-exported STL, OGEN CAD documents, a generated `.cear` recording) | Apache License 2.0, as part of the software test suite |
| `software/assets/studio-*.png` | Screenshots of the CEA-Kinematics Studio running simulated data | Apache License 2.0 |
| `hardware/documentation/photographs/` | Photographs of the physical rover and quadcopter prototypes | **All Rights Reserved** (see [`hardware/LICENSE.md`](hardware/LICENSE.md)) |
| `hardware/documentation/videos/` | 5.7-second bench video of the rover prototype | **All Rights Reserved** (see [`hardware/LICENSE.md`](hardware/LICENSE.md)) |
| `hardware/simulation/cea_kinematics/` | Procedural OGEN simulation models: generator sources, assembly sources, OBJ meshes | **All Rights Reserved** (see [`hardware/simulation/cea_kinematics/LICENSE.md`](hardware/simulation/cea_kinematics/LICENSE.md)) |
| Third-party dependencies (not stored here) | IXWebSocket, React, Three.js, uPlot, FlexLayout, CloudCaisson, OGEN | Their own licences: see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |

## What "All Rights Reserved" means here

The hardware photographs, the bench video and the simulation models are published so that the project can be viewed and
documented. No licence to copy, redistribute, modify, or reuse them (including for training data sets or in other
projects) is granted beyond what GitHub's Terms of Service give to users of the platform (viewing and forking within
GitHub). To ask for permission, contact the repository owner.

No licence has been chosen for any hardware **design**, because no hardware design sources (mechanical CAD, schematics,
PCB layouts, wiring diagrams, firmware, flight-controller parameters) are part of this repository: see
[`hardware/README.md`](hardware/README.md).

## Mixed-origin files

* The OBJ meshes and `CeaMeshes.cpp` were produced by the owner's OGEN procedural mesh writer, which stamps a licence
  label into each file. That label read "CC0" in the original output. Because these assets are All Rights Reserved, the
  label was replaced in the published copies by an All Rights Reserved notice. No other content was changed
  (details in [`hardware/simulation/cea_kinematics/PROVENANCE.md`](hardware/simulation/cea_kinematics/PROVENANCE.md)).
* The Apache-2.0 software links against CloudCaisson at build time (also Apache-2.0, not included here).
