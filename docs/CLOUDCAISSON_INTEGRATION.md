# Building CEA-Kinematics with CloudCaisson

**This repository cannot be built on its own.** The software in `software/` is an extension of
[CloudCaisson](https://github.com/seekumuran/cloudcaisson), a separate C++20 infrastructure platform. CloudCaisson is the
parent build: it provides the toolchain settings, sanitizers, warnings, GoogleTest, the `blackbox_add_test()` helper and
the `adapters`, `policy` and `ledger` modules that the robotics code uses. CloudCaisson is **not** copied into this
repository, and no CloudCaisson code is duplicated here.

## Verified combination

| | |
| :--- | :--- |
| CloudCaisson | GitHub `main`, tested at commit `d6a89b5`. The code was developed on `b96ad83`, and `d6a89b5` differs from it only in `README.md`. |
| CEA-Kinematics | this repository, `software/` |
| Toolchain | Windows 11, LLVM-MinGW (Clang 23.1.6), CMake 4.5, Ninja, Python 3.10, Node 24 |
| Tested | Debug build with AddressSanitizer + UBSan: 215 C++ tests pass, 1 skipped (`OgenReal`, which needs an OGEN executable) |
| Not tested | Linux, macOS, ThreadSanitizer. The code is written portably, but no result is claimed for those platforms. |

## One-time connection

CloudCaisson has no knowledge of this repository, so its root `CMakeLists.txt` needs a small hook that mounts
`software/` as a subdirectory. The patch is [`software/cmake/cloudcaisson-hook.patch`](../software/cmake/cloudcaisson-hook.patch)
(6 added lines, inactive unless `CEA_KINEMATICS_DIR` is set):

```sh
git clone https://github.com/seekumuran/cloudcaisson.git
git clone https://github.com/seekumuran/cea-kinematics.git
cd cloudcaisson
git apply ../cea-kinematics/software/cmake/cloudcaisson-hook.patch
```

## Build and test

```sh
cd cloudcaisson
cmake --preset dev -DCEA_KINEMATICS_DIR=../cea-kinematics        # absolute path also works
cmake --build build --target blackbox_robotics_test blackbox_geometry_test blackbox_recording_test \
      blackbox_analysis_test cea_studio_integration_test cea-studio-server cea-geometry
ctest --test-dir build -R "Robotics|Geometry|Recording|Analysis|Studio|Gateway"
```

The Studio server binary is then `build/CEA-Kinematics-SWE/src/studio/cea-studio-server`. The binary directory keeps the
name `CEA-Kinematics-SWE` so the documented output paths stay valid.

The first configure downloads IXWebSocket 11.4.6 (SHA-256 pinned) and GoogleTest, which needs network access, and applies
the one-line IXWebSocket patch (`software/cmake/patch_ixwebsocket.cmake`). The configure log prints
`patch_ixwebsocket: ... -> _blockingSend = false`.

## UI

```sh
cd cea-kinematics/software/ui
npm ci && npm run build        # produces ui/dist, installed by the CMake 'cea' component when present
```

## Release package

`software/scripts/package.py` packages a **Release** build tree of CloudCaisson that includes CEA-Kinematics:

```sh
cd cloudcaisson
cmake --preset release -DCEA_KINEMATICS_DIR=../cea-kinematics
cmake --build build-release
python ../cea-kinematics/software/scripts/package.py --build-dir build-release
```

The packaged archive installs `LICENSE` and `NOTICE` from the **CloudCaisson** checkout (the parent project's
`PROJECT_SOURCE_DIR`); this repository's own [`LICENSE`](../LICENSE), [`NOTICE`](../NOTICE) and
[`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md) apply to the software it ships.

## UI integration tests

The UI integration tests start a built `cea-studio-server`. Their default path assumes the old single-repository layout, so
point them at your build:

```sh
CEA_STUDIO_SERVER=<cloudcaisson>/build/CEA-Kinematics-SWE/src/studio/cea-studio-server.exe \
CEA_GEOMETRY_TOOL=<cloudcaisson>/build/CEA-Kinematics-SWE/src/geometry/cea-geometry.exe \
  npx vitest run            # in software/ui
```

Without the variables these suites skip themselves with a warning.

## Why it is structured this way

The robotics code uses CloudCaisson's policy, audit-ledger and adapter modules rather than re-implementing them. Copying
CloudCaisson here would fork it and let the two copies diverge, so the dependency is explicit instead.
