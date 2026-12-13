# Hardware: physical prototypes, documentation and simulation models

This directory documents the **physical prototypes** that accompany the CEA-Kinematics software and holds the
**simulation models** made with the OGEN engine. It is deliberately explicit about what exists and what does not.

## What the physical prototypes are

Two prototype vehicles were built by the repository owner:

| Prototype | Construction (as stated by the builder) | Evidence in this repository |
| :--- | :--- | :--- |
| **Rover** (4-wheel, with a servo manipulator arm) | **Custom-made chassis and custom-made wheels.** The internal electronics and the other components are off-the-shelf. | Photographs and a 5.7 s bench video: [`documentation/`](documentation/) |
| **Quadcopter drone** | **Off-the-shelf frame and off-the-shelf internal components.** | Photographs: [`documentation/`](documentation/) |

The photographs were taken on 2026-12-11. Captions describe only what is visible in each image. Where a part could not be
identified from the image, the caption says so instead of naming a model.

## What was NOT found (and is therefore not in this repository)

A search of the owner's machine, its git history and the surrounding workspace found **none** of the following. They are
**not published here, and no placeholder stands in for them**:

* mechanical CAD source files for the custom rover chassis or wheels (or any other part);
* electronics schematics, PCB designs, Gerber files, or a bill of materials;
* wiring diagrams;
* rover firmware (for example the ESP32-S3 controller) or drone firmware;
* flight-controller parameter files (for example Pixhawk / ArduPilot parameters);
* measured dimensions of the prototypes, or any hardware test data.

If any of these exist elsewhere they can be added later after review. Until then, nothing in this repository describes a
reproducible hardware design.

## Software and hardware are not connected by evidence

**The CEA-Kinematics software has not been validated against the physical prototypes.** Its rover, drone and sensor
devices are software simulations (`../software/`). No code in this repository drives the real vehicles, and no
measurement from them is used. The simulation models below are visual and kinematic stand-ins, not measurements.

## Contents

| Path | What it is | Licence |
| :--- | :--- | :--- |
| [`documentation/photographs/`](documentation/photographs/) | A hero photograph and 17 component photographs with captions | All Rights Reserved |
| [`documentation/videos/rover-bench-video.mp4`](documentation/videos/rover-bench-video.mp4) | 5.7 s bench video of the rover prototype (1.3 MB) | All Rights Reserved |
| [`simulation/cea_kinematics/`](simulation/cea_kinematics/) | Procedural OGEN models of the rover and drone: generic simulation models, not CAD | CC0 1.0 (creator: Kumaran) |

Licensing details: [`../LICENSING.md`](../LICENSING.md).
