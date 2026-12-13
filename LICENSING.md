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
| `hardware/simulation/cea_kinematics/` | Procedural OGEN simulation models, created by Kumaran: generator sources, assembly sources, OBJ meshes | **CC0 1.0** (public domain dedication; see [`hardware/simulation/cea_kinematics/LICENSE.md`](hardware/simulation/cea_kinematics/LICENSE.md)) |
| Third-party dependencies (not stored here) | IXWebSocket, React, Three.js, uPlot, FlexLayout, CloudCaisson, OGEN | Their own licences: see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |

## What "All Rights Reserved" means here

The prototype photographs and the bench video are published so that the project can be viewed and documented. No licence
to copy, redistribute, modify, or reuse them (including for training data sets or in other projects) is granted beyond what
GitHub's Terms of Service give to users of the platform (viewing and forking within GitHub). To ask for permission, contact
the repository owner.

The OGEN procedural simulation models are the exception: they are dedicated to the public domain under CC0 1.0, as the
files themselves declare. Kumaran is the creator and is credited as such.

No licence has been chosen for any hardware **design**, because no hardware design sources (mechanical CAD, schematics,
PCB layouts, wiring diagrams, firmware, flight-controller parameters) are part of this repository: see
[`hardware/README.md`](hardware/README.md).

## Mixed-origin files

* The OBJ meshes and `CeaMeshes.cpp` carry the original "CC0" declarations written by the OGEN mesh writer, published
  unchanged and consistent with the CC0 licence above (see [`hardware/simulation/cea_kinematics/PROVENANCE.md`](hardware/simulation/cea_kinematics/PROVENANCE.md)).
* The Apache-2.0 software links against CloudCaisson at build time (also Apache-2.0, not included here).
