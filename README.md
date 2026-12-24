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

**Already flying with CUAV X7 firmware?** Follow the [upgrade guide](docs/upgrading-from-cuav-x7.md). It also has the steps for QGroundControl.

> [!WARNING]
> Always use **Load custom firmware**. Do not use the automatic firmware buttons in Mission Planner or QGroundControl. Your ground station sees the Walnut Block1 as a CUAV X7, so those buttons install CUAV X7 firmware, which has the wrong compass settings for the Walnut.

## What is different from CUAV X7 firmware

Early Walnut Block1 boards were supplied with CUAV X7 firmware, which does not have the right settings for the Walnut's sensors. This firmware:

- sets the right direction for both built-in compasses, so they calibrate normally
- leaves out settings for parts the Walnut does not have, such as the IMU heater
- shows **Walnut-Block1** as the board name

## Source code

The firmware is ArduPilot 4.7.3 built with the Walnut Block1 board files in [`hwdef`](hwdef/README.md). That page lists the exact ArduPilot version, the compiler and the build commands.

## Help

Open an issue on our [Issues page](https://github.com/WT-Avi/Walnut-Block1-Firmware/issues). Use it for questions about the source code too.

Issues are public, so please do not post private details there.

## Licence

ArduPilot and the board files here are free software under the [GNU General Public License, version 3](LICENSE). They come with no warranty. You are responsible for setting up, testing and flying your aircraft safely and lawfully.

ArduPilot is made by the ArduPilot development team and community. WTech Avionics is not part of the ArduPilot project. CUAV and X7 are names of their owner.
