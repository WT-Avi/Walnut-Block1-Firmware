# Walnut Block1 board files and build steps

The [`Walnut-Block1`](Walnut-Block1) folder holds the ArduPilot board files for the Walnut Block1 Rev 1.2. They are the files used to build the released firmware; only the comments have been edited.

| File | Use |
|---|---|
| `hwdef.dat` | Board definition: pins, ports and sensors |
| `hwdef-bl.dat` | Bootloader board definition |
| `defaults.parm` | Default settings |

These files are derived from ArduPilot's CUAV-X7 board files and are licensed under [GPL-3.0](../LICENSE).

## Changes from ArduPilot's original board files

- IST8310 compass: rotation set to `ROTATION_YAW_90`, and the generic probe on the internal bus turned off so that this rotation is used.
- RM3100 compass: Z axis mirrored with `AP_RM3100_REVERSAL_MASK 4`.
- IMU heater left out.
- ADIS16470, ICM-20649 and servo rail voltage sensing left out. The Rev 1.2 board does not have them.
- Second battery monitor inputs added.
- Default battery monitor set to analog on POWER1 (`BATT_MONITOR 4`).

Serial port order, I2C bus order and output numbering are the same as in those files, so port and output numbers do not change. The board ID (1010) is shared with another board for now, which is why ground stations may show the Walnut Block1 under another board's name.

## What the release was built with

| Item | Version |
|---|---|
| ArduPilot | Plane-4.7.3 and Copter-4.7.3, commit [`d9c5097c3d8333435712ffed86bca8ce00c4bb46`](https://github.com/ArduPilot/ardupilot/commit/d9c5097c3d8333435712ffed86bca8ce00c4bb46) |
| Compiler | GNU Arm Embedded Toolchain 10-2020-q4-major (GCC 10.2.1) |
| Bootloader | ArduPilot's original bootloader for this board ID, unchanged |

## Build it yourself

First set up ArduPilot's build tools: see [ArduPilot's Linux guide](https://ardupilot.org/dev/docs/building-setup-linux.html). Then:

```bash
git clone https://github.com/WT-Avi/Walnut-Block1-Firmware
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot
git checkout d9c5097c3d8333435712ffed86bca8ce00c4bb46
git submodule update --init --recursive

# add the Walnut Block1 board files
cp -r ../Walnut-Block1-Firmware/hwdef/Walnut-Block1 libraries/AP_HAL_ChibiOS/hwdef/
cp Tools/bootloaders/CUAV-X7_bl.bin Tools/bootloaders/Walnut-Block1_bl.bin

./waf configure --board Walnut-Block1
./waf plane
./waf copter
```

The firmware files are `build/Walnut-Block1/bin/arduplane.apj` and `build/Walnut-Block1/bin/arducopter.apj`.
