<p align="center"><img src="docs/images/walnut-autopilot.png" alt="Walnut Autopilot" width="240"></p>

# Walnut Block1 firmware

Official firmware for the Walnut Block1 autopilot by WTech Avionics. The Walnut Block1 runs [ArduPilot](https://ardupilot.org), the open-source autopilot software.

<p align="center"><img src="docs/images/walnut-block1-case.png" alt="Walnut Block1 in its case (computer drawing)" width="640"></p>

## Which file do I need?

This firmware is for **Walnut Block1 Rev 1.2** boards only.

| Your aircraft | File |
|---|---|
| Fixed wing or VTOL plane | `arduplane-4.7.3-Walnut-Block1.apj` |
| Multicopter | `arducopter-4.7.3-Walnut-Block1.apj` |

## How to install

1. Download the file for your aircraft from the [Releases page](https://github.com/WT-Avi/Walnut-Block1-Firmware/releases).
2. Remove the propellers, or make the engine safe. Unplug the flight battery and connect the autopilot by USB.
3. In Mission Planner, open **Setup > Install Firmware** and click **Load custom firmware**. Choose the file you downloaded.
4. Connect, then set up and calibrate the aircraft before you fly.

For ports, wiring and first setup, see the user manual: [PDF](docs/manual/walnut-block1-rev1.2-user-manual-edition1.pdf) or [web version](docs/manual/walnut-block1-rev1.2-user-manual.md).

**Already flying with the legacy firmware?** Follow the [upgrade guide](docs/upgrading-from-legacy-firmware.md). It also has the steps for QGroundControl.

> [!WARNING]
> Always use **Load custom firmware**. Do not use the automatic firmware buttons in Mission Planner or QGroundControl. Your ground station may show the Walnut Block1 under another board's name, so those buttons install the wrong firmware, which has the wrong compass settings for the Walnut.

## What is different from the legacy firmware

Early Walnut Block1 boards were supplied with legacy firmware, which does not have the right settings for the Walnut's sensors. This firmware:

- sets the right direction for both built-in compasses, so they calibrate normally
- leaves out settings for parts the Walnut does not have, such as the IMU heater
- shows **Walnut-Block1** as the board name

## Flight results

Walnut 1.1 flew about as steadily as an FMUv6C-standard autopilot on a fixed-wing turbojet-powered aircraft. Read the [flight benchmark](docs/test-reports/walnut-1.1-flight-benchmark.pdf) (PDF). These flights used Walnut 1.1 with the legacy firmware. We will add more results as flights are completed.

On a heavy octocopter, Walnut 1.2 held its position in Loiter within 0.3 m and its height within 0.1 m with the sticks let go, about as tightly as a leading commercial unit on the same aircraft. It also flew an automatic waypoint mission and landed itself within 1 m of home. Read the [octocopter flight benchmark](docs/test-reports/walnut-1.2-flight-benchmark.pdf) (PDF).

## Environmental standard

The Walnut Block1 Rev 1.2 hardware has been **assessed by analysis** against MIL-STD-810H Change 1. It has not been tested in a lab. Lab qualification is planned for a later hardware revision.

| Method | Test | Level | Rev 1.2 result |
|---|---|---|---|
| 501.7 | High temperature, storage | 71 °C, daily cycle | Meets by analysis |
| 501.7 | High temperature, operating | 49 °C air, daily cycle | Met by analysis up to 40 °C air with a finned case and a fan. Full 49 °C planned for a later revision |
| 502.7 | Low temperature | −40 °C operating, −46 °C storage | Met by analysis down to −20 °C operating and −25 °C storage, set by connector and switch ratings |
| 513.8 | Acceleration | 16.5 G forward operating, 18 G structural | Meets by analysis |
| 514.8 | Vibration | 7.7 G rms random, 1 hour per axis | Meets by analysis |
| 516.8 | Shock | 20 G functional shock, 122 cm drop in its box | Meets by analysis |
| MIL-STD-461G | Electromagnetic interference, aircraft, safety-critical | 200 V/m radiated field; conducted, cable injection, transient and 8 kV ESD tests | Not tested. These can only be shown by a lab test, planned for a later revision with the power unit |

"Meets by analysis" means the board was checked against the standard's levels on paper. It is not a test result.

## Source code

The firmware is ArduPilot 4.7.3 built with the Walnut Block1 board files in [`hwdef`](hwdef/README.md). That page lists the exact ArduPilot version, the compiler and the build commands.

## Help

Open an issue on our [Issues page](https://github.com/WT-Avi/Walnut-Block1-Firmware/issues). Use it for questions about the source code too.

Issues are public, so please do not post private details there.

## Licence

ArduPilot and the board files here are free software under the [GNU General Public License, version 3](LICENSE). They come with no warranty. You are responsible for setting up, testing and flying your aircraft safely and lawfully.

ArduPilot is made by the ArduPilot development team and community. WTech Avionics is not part of the ArduPilot project.
