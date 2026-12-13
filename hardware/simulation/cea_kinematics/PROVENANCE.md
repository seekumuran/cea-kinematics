# Provenance and changes from the source files

**Source:** `examples/cea_kinematics/` of the owner's OGEN ("Phisiks") working tree, where it was not yet committed
to version control. Creator: Kumaran (GitHub: seekumuran). Predecessor: an earlier "Old-McDonald" project, which is **not**
published; `CeaSpec.h` and `CeaMeshes.cpp` mention it as the origin of the modelling approach.

## Published

| Path | Files | Notes |
| :--- | :--- | :--- |
| `src/CeaSpec.h` | 1 | Dimensional constants and layout of the models |
| `src/CeaKit.{h,cpp}`, `src/CeaMaterials.{h,cpp}` | 4 | Helpers the assemblies need (part placement, materials). Included because `RoverAssembly` and `DroneAssembly` include them; not listed in the original request, so they are flagged for review |
| `src/RoverAssembly.{h,cpp}`, `src/DroneAssembly.{h,cpp}` | 4 | The rover and drone scene assemblies |
| `tools/CeaMeshes.cpp` | 1 | Deterministic mesh generator (804 lines) |
| `assets/meshes/cea/*.obj` | 78 | Meshes referenced by the rover/drone assemblies and the kit |
| `assets/meshes/kit/{rod,tube_bend}.obj` | 2 | Tubing primitives used by the assemblies |

## Deliberately not published

* Director, video and showcase code: `BuildSequence`, `Motion`, `StudioScene`, `FieldScene`, `CadInk`, `director/`,
  `video/`, `cea.cmake`.
* Greenhouse/field meshes used only by the excluded field scene (`gh_*`, `bed_*`, `plant_*`, `pad_mat`), and nine meshes
  that no code references (`crop_ring`, `dock_*`, `pad_marking`, `drone_gear`, `rover_fender_brackets`, `rover_motors`,
  `sample_*`).
* `tools/assetgen/MeshKit.h`: the OGEN mesh-writer header that `CeaMeshes.cpp` includes. It belongs to the separate OGEN
  project (MIT) and is not redistributed here.

## Content changes

None. Every published source and mesh file is byte-identical to the original, including the original "CC0" declarations
(OBJ header lines and the comment in `CeaMeshes.cpp`). The two files that were not published (`MeshKit.h` and the director code)
are listed above.
