# CEA-Kinematics simulation models (OGEN)

Procedural 3D models of the rover and the drone, built with the OGEN engine. They are **generic simulation and visual
models**. They are **not**:

* measured mechanical CAD of the physical prototypes,
* manufacturing drawings,
* or validated engineering designs.

## How they relate to the physical prototypes

The models were styled after the prototype photographs in [`../../documentation/photographs/`](../../documentation/photographs/)
(open black chassis tub, yellow fenders, knobby tyres on blue rims, servo arm with claw, an ESP32-S3-class board, motor
drivers, a Pixhawk 2.4.8-style flight controller on a damped mount, a GPS puck on a mast, ...). **No dimension was measured
on the prototypes.** Where a part has public outline dimensions the models use them (for example the Pixhawk 2.4.8 case,
81.5 x 50 x 15.5 mm); every other part is a generic model of its component class. Landing gear and similar parts that are
not visible in the photographs are generic. See the comments in `src/CeaSpec.h`.

## Contents

| Path | Purpose |
| :--- | :--- |
| `src/CeaSpec.h` | Dimensional constants and layout |
| `src/RoverAssembly.*`, `src/DroneAssembly.*` | Build the rover and drone scenes from parts |
| `src/CeaKit.*`, `src/CeaMaterials.*` | Part placement and material helpers used by the assemblies |
| `tools/CeaMeshes.cpp` | Deterministic OBJ generator |
| `assets/meshes/cea/`, `assets/meshes/kit/` | 80 OBJ meshes |

## Building

These sources need the OGEN SDK and its `Ogen/...` headers and `MeshKit.h` (separate project:
<https://github.com/seekumuran/open-geometry-engine>), which this repository does not contain. Nothing here is built by
`software/`; the CEA-Kinematics software does not depend on these files. The OBJ meshes can be opened in any mesh viewer.

## Licence

**CC0 1.0** (public domain dedication), creator Kumaran (GitHub: seekumuran): see [`LICENSE.md`](LICENSE.md). Not Apache-2.0.
Changes from the source files: [`PROVENANCE.md`](PROVENANCE.md).
