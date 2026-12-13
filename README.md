# CEA-Kinematics

A robotics engineering and simulation platform for an agricultural rover and a quadcopter, built on
[CloudCaisson](https://github.com/seekumuran/cloudcaisson), together with documentation of the **physical rover and
quadcopter prototypes** and **procedural simulation models** of both.

![The builder with the rover prototype and the quadcopter prototype](hardware/documentation/photographs/hero-rover-and-drone.jpg)

*The builder with the two physical prototypes: the 4-wheel rover with a servo arm, and the quadcopter.*

> **What this repository is, and is not.**
> It contains a software platform that **simulates** rovers, drones and sensors, plus photographs and a video of real
> prototype hardware. The software has **not** been validated against that hardware, and the repository does **not**
> contain the hardware's design sources or firmware (see [Hardware and software status](#hardware-and-software-status)).
> The software also **cannot be built without CloudCaisson**, which is a separate repository
> (see [Relationship with CloudCaisson](#relationship-with-cloudcaisson)).

## Contents

1. [Software architecture](#software-architecture)
2. [Relationship with CloudCaisson](#relationship-with-cloudcaisson)
3. [Physical rover prototype](#physical-rover-prototype)
4. [Physical drone prototype](#physical-drone-prototype)
5. [Component photographs](#component-photographs)
6. [Bench video](#bench-video)
7. [OGEN simulation models](#ogen-simulation-models)
8. [Hardware and software status](#hardware-and-software-status)
9. [Build and installation](#build-and-installation)
10. [Testing and verification](#testing-and-verification)
11. [Repository structure](#repository-structure)
12. [Licensing](#licensing)
13. [Known limitations and future development](#known-limitations-and-future-development)

## Software architecture

The software lives in [`software/`](software/) (C++20 backend, React/TypeScript Studio UI). Its details are in
[`software/README.md`](software/README.md) and [`software/docs/`](software/docs/).

![CEA-Kinematics Studio](software/assets/studio-1600x900.png)

*The Studio running entirely on simulated data.*

| Component | Role |
| :--- | :--- |
| **Robotics core** (`bb-robotics`) | Device model and registry, topic bus, telemetry, hardware abstraction layer, policy/audit seams, device management (create, configure, restart, remove), deterministic fault injection and recovery |
| **Virtual hardware and simulation** | Simulated rover (LiDAR), drone (GPS + IMU) and scalar sensors in a configurable environment (`street`, `open_field`, `obstacle_course`, ...) |
| **Gateway** (`bb-gateway`) | Client frame contract, authentication, sessions |
| **Recording and playback** (`bb-recording`) | Persistent `.cear` telemetry recordings with crash recovery, seeking and speed control |
| **Geometry and OGEN integration** (`bb-geometry`) | Validated STL import with an explicit unit/frame manifest, BVH triangle meshes for LiDAR and collision, optional OGEN PAI process adapter |
| **Analysis and intelligence** (`bb-analysis`) | Statistics, explainable anomaly detection and engineering metrics, live and over stored recordings |
| **Studio server** (`cea-studio-server`) | Loopback WebSocket server (IXWebSocket, with a [one-line patch](software/cmake/patch_ixwebsocket.cmake) and a Release regression test) |
| **Engineering Studio** (`software/ui`) | Dockable web workspace: 3D viewport, plots, devices, diagnostics, recordings, playback, intelligence |
| **Release tooling** | Install rules, packaging with a SHA-256 manifest, clean-install smoke test, uninstall, launcher |

The release is local and single-user: the server binds `127.0.0.1`, there is no TLS, and bearer tokens are printed on the
console. It is **not** suitable for remote or untrusted-network use ([`software/docs/DEPLOYMENT.md`](software/docs/DEPLOYMENT.md)).

## Relationship with CloudCaisson

[CloudCaisson](https://github.com/seekumuran/cloudcaisson) is a separate C++20 infrastructure platform. CEA-Kinematics is
an **extension** of it, not a fork: the robotics code reuses CloudCaisson's `adapters`, `policy` and `ledger` modules,
its CMake toolchain and sanitizer configuration, GoogleTest integration and the `blackbox_add_test()` helper.

* CloudCaisson is **not included** in this repository and nothing from it is duplicated.
* The software therefore **does not build or deploy independently**. It is built as a subdirectory of a CloudCaisson
  checkout, connected by a one-time 6-line CMake hook ([`software/cmake/cloudcaisson-hook.patch`](software/cmake/cloudcaisson-hook.patch)).
* Verified against CloudCaisson `main` at commit `d6a89b5`. Steps: [`docs/CLOUDCAISSON_INTEGRATION.md`](docs/CLOUDCAISSON_INTEGRATION.md).

## Physical rover prototype

A 4-wheel rover with a servo manipulator arm. As stated by the builder:

* **custom-made chassis**;
* **custom-made wheels**;
* internal electronics and the other components are **off-the-shelf**.

Visible in the photographs: a black chassis tub with a perforated top plate, yellow fenders, four knobby tyres on blue
rims, gearmotors, two motor-driver boards, an ESP32-S3-class development board, a PCA9685-type servo driver, a breadboard,
a battery pack, and a servo arm with a claw gripper. A 2D LiDAR marked "RPLIDAR" is also photographed, on a desk rather
than mounted on the rover, so its role on the vehicle is not shown.

## Physical drone prototype

A quadcopter. As stated by the builder, the **frame and all internal components are off-the-shelf**. Visible in the
photographs: a black four-arm frame, four brushless motors with propellers, four speed controllers (ESCs, one labelled
"30A"), a Pixhawk 2.4.8 flight controller on dampers, a GPS/compass puck on a mast (ReadyToSky logo), and an I2C splitter
board.

## Component photographs

Full-size images with detailed captions: [`hardware/documentation/photographs/`](hardware/documentation/photographs/README.md).
Captions describe only what is visible; no model is named where it could not be identified.

| | | |
| :---: | :---: | :---: |
| <img src="hardware/documentation/photographs/components/rover-with-arm.jpg" width="260"><br>Rover with arm | <img src="hardware/documentation/photographs/components/rover-wheel.jpg" width="260"><br>Rover wheel | <img src="hardware/documentation/photographs/components/rover-electronics-bay.jpg" width="260"><br>Rover electronics bay |
| <img src="hardware/documentation/photographs/components/rover-motor-drivers.jpg" width="260"><br>Motor-driver boards | <img src="hardware/documentation/photographs/components/esp32-s3-class-board.jpg" width="260"><br>ESP32-S3-class board | <img src="hardware/documentation/photographs/components/pca9685-servo-driver.jpg" width="260"><br>PCA9685-type servo driver |
| <img src="hardware/documentation/photographs/components/servo-arm.jpg" width="260"><br>Servo arm | <img src="hardware/documentation/photographs/components/lidar-rplidar-marked.jpg" width="260"><br>LiDAR marked "RPLIDAR" | <img src="hardware/documentation/photographs/components/rover-side-panel.jpg" width="260"><br>Rover side panel |
| <img src="hardware/documentation/photographs/components/drone-overview.jpg" width="260"><br>Quadcopter | <img src="hardware/documentation/photographs/components/drone-frame-and-escs.jpg" width="260"><br>Frame and ESCs | <img src="hardware/documentation/photographs/components/drone-pixhawk-2-4-8.jpg" width="260"><br>Pixhawk 2.4.8 |
| <img src="hardware/documentation/photographs/components/drone-gps-mast.jpg" width="260"><br>GPS mast | <img src="hardware/documentation/photographs/components/drone-motor-and-propeller.jpg" width="260"><br>Motor and propeller | <img src="hardware/documentation/photographs/components/drone-i2c-splitter.jpg" width="260"><br>I2C splitter |

Two further rover photographs (under assembly; ESP32 beside a motor driver) are in the
[photograph index](hardware/documentation/photographs/README.md).

## Bench video

[`hardware/documentation/videos/rover-bench-video.mp4`](hardware/documentation/videos/rover-bench-video.mp4): a 5.7-second
clip (1.3 MB) of the rover prototype on a bench with its electronics bay open. It is documentation of the build only: it
does not show the CEA-Kinematics software controlling the vehicle. (GitHub plays the file on its page; the link opens it.)

## OGEN simulation models

[`hardware/simulation/cea_kinematics/`](hardware/simulation/cea_kinematics/README.md) holds procedural 3D models of the rover
and drone made with the OGEN engine: generator and assembly sources and 80 OBJ meshes.

> These are **generic simulation models**. They are **not** measured mechanical CAD, manufacturing drawings or validated
> engineering designs. They were styled after the photographs; no dimension was measured on the prototypes.

Created by Kumaran. **CC0 1.0** (public domain dedication, as declared in the files); see [Licensing](#licensing).

## Hardware and software status

| Item | Status |
| :--- | :--- |
| Physical rover and quadcopter prototypes | **Built** by the owner; documented here only by photographs and a short video |
| Software platform and simulated devices | **Implemented and tested in simulation** (see [Testing](#testing-and-verification)) |
| Software validated against the physical prototypes | **No.** It has never been connected to them; no real hardware protocol is implemented |
| OGEN simulation models | **Implemented** as generic visual/kinematic models |
| Mechanical CAD source of the custom chassis/wheels | **Not found. Not included.** |
| Electronics schematics, PCB designs, wiring diagrams, bill of materials | **Not found. Not included.** |
| Rover firmware (e.g. ESP32-S3) and drone firmware | **Not found. Not included.** |
| Flight-controller parameter files (Pixhawk/ArduPilot) | **Not found. Not included.** |
| Autonomy stack running on the real vehicles | **Not found. Not included.** |

"Not found" means the files were not located on the owner's machine, in its git history or in the surrounding workspace
during preparation of this repository. No placeholder files have been created for them. Details:
[`hardware/README.md`](hardware/README.md).

## Build and installation

Requirements, verified combination and exact commands: [`docs/CLOUDCAISSON_INTEGRATION.md`](docs/CLOUDCAISSON_INTEGRATION.md).

```sh
git clone https://github.com/seekumuran/cloudcaisson.git
git clone https://github.com/seekumuran/cea-kinematics.git
cd cloudcaisson
git apply ../cea-kinematics/software/cmake/cloudcaisson-hook.patch       # one-time hook (6 lines)
(cd ../cea-kinematics/software/ui && npm ci && npm run build)
cmake --preset dev -DCEA_KINEMATICS_DIR=../cea-kinematics
cmake --build build --target cea-studio-server cea-geometry
./build/CEA-Kinematics-SWE/src/studio/cea-studio-server --port 8765
```

Requirements: CMake 3.25+, Ninja, a C++20 compiler (verified with LLVM-MinGW/Clang 23 on Windows 11), Python 3, Node.js 20+
(verified with 24), and network access on first configure (IXWebSocket and GoogleTest are downloaded from pinned URLs).
Packaging, install, run and uninstall: [`software/docs/DEPLOYMENT.md`](software/docs/DEPLOYMENT.md). OGEN is optional.

## Testing and verification

Verified on Windows 11 (LLVM-MinGW, Debug + AddressSanitizer + UBSan) from the split-repository layout:

* **C++**: 215 tests pass, 1 skipped (`OgenReal`, needs an OGEN executable).
* **UI**: 171 tests pass (151 unit/component tests; 20 integration tests that run the real `cea-studio-server`, including the Release WebSocket-latency regression, against a Release build).
* **Release packaging**: a Release build was packaged (`package.py`, 22 files + manifest, 3.2 MB) and passed the clean-install smoke test (`smoke_install.py`: checksums, manifest, no toolchain DLLs, loopback-only, uninstall).

**Not verified:** Linux, macOS and ThreadSanitizer have not been run. Nothing has been tested against physical hardware.
Test strategy, stress and security results: [`software/docs/HARDENING.md`](software/docs/HARDENING.md),
[`software/docs/DEPLOYMENT.md`](software/docs/DEPLOYMENT.md).

## Repository structure

```
cea-kinematics/
├── README.md, LICENSE, NOTICE, LICENSING.md, THIRD_PARTY_NOTICES.md
├── docs/
│   └── CLOUDCAISSON_INTEGRATION.md      how to build with CloudCaisson
├── software/                            Apache-2.0: the CEA-Kinematics software
│   ├── CMakeLists.txt, cmake/           targets, pinned IXWebSocket + patch, CloudCaisson hook patch
│   ├── include/, src/                   robotics, gateway, recording, geometry, analysis, studio server
│   ├── ui/                              React/TypeScript Studio
│   ├── tests/, bench/                   C++ tests, fixtures, benchmarks
│   ├── scripts/                         launch, package, smoke-install, uninstall, diagnostics
│   ├── docs/, assets/                   design and deployment docs, Studio screenshots
│   └── RELEASE_NOTES.md
└── hardware/                            photos/video: All Rights Reserved; simulation models: CC0 (not Apache-2.0)
    ├── README.md, LICENSE.md
    ├── documentation/
    │   ├── photographs/                 hero photo + components/ (17 photos) + captions
    │   └── videos/                      5.7 s rover bench video
    └── simulation/cea_kinematics/       OGEN procedural models (sources + 80 OBJ meshes, CC0)
```

## Licensing

| Part | Licence |
| :--- | :--- |
| Software (`software/`) | **Apache License 2.0**: [`LICENSE`](LICENSE), [`NOTICE`](NOTICE) |
| Prototype photographs | **All Rights Reserved** |
| Prototype bench video | **All Rights Reserved** |
| OGEN procedural simulation models (`hardware/simulation/`) | **CC0 1.0**, creator Kumaran (as declared inside the files). Not Apache-2.0 |
| Third-party dependencies | Their own licences: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |

The Apache-2.0 licence does **not** extend to anything under `hardware/`. Full layout and the boundaries between
software and hardware assets: [`LICENSING.md`](LICENSING.md).

## Known limitations and future development

* **Simulation only.** No real hardware adapters exist; the software has not been run against the prototypes.
* **Local and single-user.** No TLS or Noise transport; tokens are printed on the console and cannot be revoked early.
  Remote use is a documented release blocker.
* **Not standalone.** Building requires a CloudCaisson checkout and a hook patch.
* **Platforms.** Verified on Windows only; Linux, macOS and ThreadSanitizer results do not exist yet.
* **Missing engineering sources.** Mechanical CAD, schematics, wiring diagrams, firmware and flight-controller
  parameters were not found; reconstructing or adding them is future work.
* **Simulation models** are generic and unmeasured.

Possible next steps: real hardware adapters and a hardware-in-the-loop test plan, measured CAD of the custom chassis and
wheels, schematics and wiring documentation of the electronics, published firmware and parameter files, transport
security, and Linux/macOS verification.
