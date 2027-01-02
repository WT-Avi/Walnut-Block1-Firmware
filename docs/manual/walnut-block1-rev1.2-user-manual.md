<img src="images/walnut-emblem.png" alt="Walnut Autopilot emblem" width="240">

# Walnut Block1 Autopilot, Rev 1.2: User Manual

Edition 1.4 · January 2027 · WTech Avionics

This manual covers the Walnut Block1 autopilot, hardware revision 1.2.

## 1. Before you start

**Disclaimer.** Read this manual before you install or fly the Walnut Block1. The autopilot runs open-source ArduPilot firmware. You are responsible for setting up, testing and flying your aircraft safely and lawfully. WTech Avionics is not liable for loss or damage from incorrect installation, incorrect settings or unsafe flying.

**Safety.**

- Fly only where it is allowed. Keep clear of airports, restricted areas, crowds and bad weather.
- Remove propellers, or make the engine safe, while you set up and test on the bench.
- Do a full ground check (sensors, control surfaces, radio and failsafes) before the first flight and after every change.

## 2. Product overview

Walnut Block1 is WTech Avionics' Pixhawk-class autopilot. It follows the Pixhawk FMUv5–v6 design in one compact unit: processor, three IMUs, two barometers, two compasses, parameter memory and a microSD card for logs.

**Directions.** Forward is the end with the row of JST-GH connectors, marked by the FORWARD arrow on the lid. The servo header is at the back and the USB-C port is on the right-hand side.

![Walnut Block1 in its aluminium case, 3D view (illustration)](images/case-isometric-revB.png)

![Walnut Block1 in its aluminium case, top view (illustration)](images/case-top-revB.png)

## 3. Online resources

- Walnut firmware downloads: <https://github.com/WT-Avi/Walnut-Block1-Firmware/releases>
- This manual, latest edition: <https://github.com/WT-Avi/Walnut-Block1-Firmware/tree/main/docs/manual>
- Ground control software: Mission Planner (Windows) or QGroundControl (Windows, macOS, Linux, Android).
- ArduPilot documentation: <https://ardupilot.org>
- Support: open an issue at <https://github.com/WT-Avi/Walnut-Block1-Firmware/issues>. Issues there are public, so leave out anything private.

## 4. What's in the box

The contents of your kit are listed on your order. The picture below shows a typical kit as an illustration; your kit may differ.

![Typical kit contents (illustration, not to scale)](images/packing-list.png)

## 5. Hardware specifications

| Item | Walnut Block1 Rev 1.2 |
| --- | --- |
| Processor | STM32H743XIH6, 32-bit Arm Cortex-M7, 400 MHz, 2 MB flash, 1 MB RAM |
| IMUs | ICM-42688-P, BMI088, ICM-20689 |
| Barometers | 2 × MS5611 |
| Compasses | IST8310 and RM3100 (internal) |
| Parameter storage | FM25V05 FRAM |
| Log storage | microSD card slot |
| Serial ports | TELEM1 and TELEM2 (with flow control), GPS1, GPS2, DEBUG |
| I2C | 4 buses (I2C1 to I2C4) |
| CAN | 2 buses (CAN1, CAN2) |
| External SPI | 1 port (SPI5, two chip selects) |
| PWM outputs | 14: MAIN 1–8 and AUX 9–14 (AUX can also be used as capture inputs) |
| RC input | PPM or SBUS on the RC row of the servo header (DSM is not supported) |
| Analog inputs | Battery voltage and current (POWER1), ADC 3.3 V, ADC 6.6 V, RSSI (J5) |
| Power inputs | POWER1 (analog power module), POWER2 (CAN power module), USB-C, with automatic switching between them |
| Safety switch, buzzer | On the GPS1 connector |
| Debug | Console and SWD on the DEBUG port |
| USB | USB-C, full speed |
| Size | Aluminium case 105 × 47 × 15 mm; 135 mm long over the mounting ears |
| Mounting | 4 mounting ears with rubber grommets |

**Supported firmware.** ArduPilot, Walnut-Block1 build: ArduPlane 4.7.3 and ArduCopter 4.7.3, from the download page in section 3.

## 6. Operating conditions

| Item | Value |
| --- | --- |
| POWER1 and POWER2 input | Regulated 5 V supply (5.0–5.3 V) |
| 5 V supply in flight | Keep the autopilot's 5 V at or above 4.75 V at all times, including short dips when radios or servos draw current. |
| USB input | 5 V, bench use only |
| Servo rail | Not limited or regulated by the autopilot. Use a voltage that suits your servos. A maximum voltage for the rail is not published yet. |
| Logic level of the TELEM, GPS and DEBUG ports and the PWM outputs | **5 V** (see section 8) |

The servo rail does not power the autopilot. Connect at least one power module (POWER1 or POWER2) for flight. USB power is for bench work only.

**Powering devices from the ports.** The 5 V pin on each JST-GH port is for low-current devices such as GPS modules, compasses, airspeed sensors and low-power telemetry radios. High-power telemetry radios (1 W class, which can draw about 1 A while sending), video transmitters, companion computers and other high-current devices need their own 5 V supply: connect only the port's signal and GND wires to them.

**Logic levels.** The TELEM, GPS and DEBUG ports use 5 V logic (section 8). If a radio uses 3.3 V logic, check in its own manual that its serial input accepts 5 V, or fit a level shifter.

**Environmental limits.** The temperature, acceleration, vibration and shock limits were assessed by analysis against MIL-STD-810H Change 1. They have not been lab tested. Keep the unit inside them. The electromagnetic interference row is different: it has not been tested or assessed at all.

| Condition | Limit |
| --- | --- |
| Cold, operating | Down to −20 °C (limited by the switches) |
| Cold, storage | Down to −25 °C (limited by the connectors) |
| Hot, operating (provisional) | Up to about 40 °C air temperature, in the finned case with cooling air flowing over it. This limit is provisional until the supply current has been measured. |
| Acceleration | 16.5 G forward, operating |
| Vibration | 7.7 G rms |
| Shock | 20 G, functional |
| Electromagnetic interference (MIL-STD-461G, aircraft, safety-critical) | **Not tested.** The test levels are a 200 V/m radiated field, plus conducted, cable injection, transient and 8 kV ESD tests. These can only be shown by a lab test, planned for a later revision with the power unit. |

## 7. Ports and pinouts

All signal ports are JST-GH 1.25 mm. Pin 1 is 5 V and the last pin is GND, as on other Pixhawk-standard autopilots. The pin lists below start at pin 1.

![Port map, top view of the case with the nose on the left (illustration)](images/case-port-map-revB.png)

The port names and servo header row labels are printed in white on the lid; POWER1 and POWER2 are marked on the back wall. Servo header rows, from the front: RC, BEC, then 1 to 14.

**Front edge (JST-GH)**

| Port | Use | Pinout | Firmware |
| --- | --- | --- | --- |
| TELEM1 (6-pin) | Telemetry radio, companion computer (5 V logic) | 5V, TX, RX, CTS, RTS, GND | SERIAL1 |
| TELEM2 (6-pin) | Second telemetry or other serial device (5 V logic) | 5V, TX, RX, CTS, RTS, GND | SERIAL2 |
| GPS1 (10-pin) | GPS module with compass, safety switch, buzzer (5 V logic) | 5V, TX, RX, SCL, SDA, safety switch, safety LED, pin 8 reserved, buzzer, GND | SERIAL3, I2C1 |
| GPS2 (6-pin) | Second GPS or serial device (5 V logic) | 5V, TX, RX, SCL, SDA, GND | SERIAL4, I2C2 |
| SPI (7-pin) | External SPI sensor | 5V, SCK, MISO, MOSI, CS1, CS2, GND | SPI5 |
| CAN1, CAN2 (4-pin) | DroneCAN GPS, airspeed, power module, ESCs | 5V, CAN\_H, CAN\_L, GND | CAN1, CAN2 |
| I2C1 to I2C4 (4-pin) | I2C sensors, e.g. airspeed | 5V, SCL, SDA, GND | I2C1–I2C4 |
| ADC (4-pin) | Analog sensors | 5V, ADC 3.3 V, ADC 6.6 V, GND | — |
| J5 (3-pin) | RSSI input: analog signal strength from the receiver | 5V, RSSI in, GND | RSSI input |
| DEBUG (6-pin) | Console and SWD, for service only (5 V logic) | 5V, TX, RX, SWDIO, SWCLK, GND | SERIAL6 |

Notes:

- **GPS1 pin 8** is reserved. Do not use it.
- **I2C3** is shared with the internal IST8310 compass at address 0x0E. Do not connect another device with address 0x0E to I2C3.
- **CAN termination.** Each CAN port has a built-in 120 Ω terminator.

**Back edge**

| Port | Use | Pinout |
| --- | --- | --- |
| POWER1 (JST-XH 2.5 mm, 6-pin) | Analog power module; first-priority supply | 5V, 5V, current, voltage, GND, GND |
| POWER2 (JST-XH 2.5 mm, 6-pin) | CAN power module; second-priority supply | 5V, 5V, CAN\_H, CAN\_L, GND, GND |
| Servo header (3 × 16, 2.54 mm) | RC receiver and servos/ESCs | See below |

**Servo header.** Each row is labelled on the case lid: RC, BEC, then 1 to 14. This manual uses the same labels.

| Row (lid label) | Signal pin | "+" pin | GND pin |
| --- | --- | --- | --- |
| RC | RC input (PPM or SBUS) | 5 V output to the receiver | GND |
| BEC | (no signal) | Servo rail in: plug the BEC here | GND |
| 1–8 | MAIN 1–8 | Servo rail | GND |
| 9–14 | AUX 9–14 | Servo rail | GND |

> **Warning.** The "+" pin in the RC row is a 5 V **output** for the receiver. Never plug a BEC or battery into the RC row; plug the BEC into the BEC row. Never plug the receiver into a numbered row (1 to 14): those rows carry the servo rail voltage from the BEC.

**Side**

| Port | Use |
| --- | --- |
| USB-C | Setup, firmware loading, ground station. Full speed. |
| microSD | Flight logs. Use a good-quality card. |

![Case sides: SW1 and SW2 push-buttons, USB-C, microSD slot and status LED window (illustration)](images/case-sides-revB.png)

The SW1 and SW2 push-buttons are on the left side of the case and are for service use. USB-C, the microSD slot and the status LED window are on the right side.

## 8. Important warnings

- **5 V logic.** The TELEM1, TELEM2, GPS1, GPS2 and DEBUG ports and the PWM outputs use 5 V logic. Any device on these ports, GPS modules included, must accept 5 V logic. Do not connect a 3.3 V-only device (for example many companion computers, USB-to-serial adapters and serial radio receivers) to them. A DroneCAN GPS on a CAN port is an alternative: the CAN bus does not depend on the logic level.
- **Firmware.** Use only the Walnut-Block1 firmware from the download page in section 3. Do **not** use the automatic firmware buttons in Mission Planner or QGroundControl: ground stations may detect the board under another board's name and install the wrong firmware, which has the wrong compass settings for the Walnut.
- **No heater.** The IMUs are not temperature-controlled.
- **Power plugs.** POWER1 and POWER2 are JST-XH 2.5 mm, not the plugs used on most other autopilots' power modules. Use the WTech cable or adapter for your power module.
- **Servo power.** The autopilot does not power the servos. Plug a separate BEC into the BEC row of the servo header.

## 9. Mounting and orientation

![Mounting orientation in the aircraft (illustration)](images/mounting-orientation.png)

1. Mount the unit through the rubber grommets in its four mounting ears, with the FORWARD arrow on the lid pointing to the nose of the aircraft and the lid facing up. Then no orientation setting is needed (AHRS\_ORIENTATION = 0).
2. If you have to mount it another way, set AHRS\_ORIENTATION to match, then redo the accelerometer and compass calibrations.
3. Mount it near the centre of gravity, on vibration-damping mounts.
4. Keep it away from power wires, ESCs, motors and steel parts. The unit has two built-in compasses. For best heading on jets and electric aircraft, use an external compass (for example in the GPS module) away from these sources.
5. Make sure the microSD slot and USB-C port stay reachable.

## 10. Wiring a typical fixed-wing aircraft

![Typical fixed-wing wiring (illustration)](images/wiring-diagram.png)

| Item | Connect to |
| --- | --- |
| Analog power module | POWER1, through the WTech POWER1 cable |
| CAN power module (optional, second supply) | POWER2, through a WTech adapter |
| GPS with compass, safety switch, buzzer (5 V logic) | GPS1 |
| DroneCAN GPS or airspeed sensor | CAN1 (enabled by default) or CAN2 |
| I2C airspeed sensor | Any I2C port except I2C3 if the sensor uses address 0x0E |
| Telemetry radio (5 V logic) | TELEM1. Power a high-power radio from its own 5 V supply. |
| RC receiver (PPM or SBUS) | RC row of the servo header, with the 3-pin lead |
| Servo BEC | BEC row of the servo header |
| Servos and ESC | Rows 1–8 (MAIN 1–8) and 9–14 (AUX 9–14); set each with SERVOn\_FUNCTION |

**RC receiver.** Connect a PPM or SBUS receiver to the RC row of the servo header (not a numbered row): signal, "+" (5 V to the receiver) and GND. The firmware detects PPM and SBUS on this input. Before the first flight, with propellers off or the engine made safe, check on the bench that every channel moves the right way in the radio calibration, and that the radio failsafe works: switch the transmitter off and check that the autopilot enters its failsafe action.

**Serial port map**

| Firmware port | Board port |
| --- | --- |
| SERIAL0 | USB |
| SERIAL1 | TELEM1 |
| SERIAL2 | TELEM2 |
| SERIAL3 | GPS1 |
| SERIAL4 | GPS2 |
| SERIAL5 | Not available on Rev 1.2. Use TELEM1, TELEM2, GPS1 or GPS2. |
| SERIAL6 | DEBUG |

**Battery monitor.** The Walnut firmware defaults to the analog module on POWER1 (BATT\_MONITOR 4, BATT\_VOLT\_PIN 16, BATT\_CURR\_PIN 17). For a Holybro PM02 V3, set BATT\_VOLT\_MULT 18.182 and BATT\_AMP\_PERVLT 36.364. For any module, check voltage and current against a meter. For a CAN power module on POWER2, set BATT\_MONITOR to 8.

## 11. Loading firmware

The Walnut firmware file ends in `.apj`. Download it from <https://github.com/WT-Avi/Walnut-Block1-Firmware/releases>.

**Mission Planner**

1. Plug the board into the computer by USB. Do not press Connect.
2. Open Setup, then Install Firmware.
3. Click **Load custom firmware** (bottom right) and choose the Walnut `.apj` file.
4. Wait until it says the upload is done, then press Connect.

**QGroundControl**

1. Open Vehicle Setup, then Firmware. Unplug the board, then plug it back in.
2. In the dialog, choose ArduPilot, tick **Advanced settings**, pick **Custom firmware file…** and choose the Walnut `.apj` file.
3. Wait until it finishes and the board reconnects.

After loading, the message window shows **Walnut-Block1** as the board name.

## 12. First setup and calibration

Do these in order, in Mission Planner (Setup, Mandatory Hardware) or QGroundControl (Vehicle Setup).

1. **Frame type** (for VTOL or multirotor setups).
2. **Accelerometer calibration**, then **Level**.
3. **Compass calibration.** Enable the internal compasses and any external one. Rotate the aircraft through all directions until every compass finishes. Reboot afterwards. Check the heading against a known direction.
4. **Radio calibration.** Move every stick and switch through its full range, and check that each channel moves the right way.
5. **Servo outputs.** Set SERVOn\_FUNCTION for each output and check directions with the propeller or engine made safe.
6. **Battery monitor.** Check voltage and current against a meter.
7. **Failsafes.** Set up the radio, battery and ground-station failsafes, and test the radio failsafe on the bench with propellers off.
8. Arm on the ground and confirm all pre-arm checks pass.

**Status light (RGB LED)** follows ArduPilot's standard colours, for example flashing blue for "disarmed, no GPS lock" and flashing green for "disarmed, GPS lock". See ardupilot.org for the full list.

## 13. Known limitations of Rev 1.2

| Item | Effect |
| --- | --- |
| Shared board ID | Ground stations may show another board's name and offer the wrong firmware. Load the Walnut firmware as a custom file (section 11). |
| Do not go back to the legacy firmware | Its compass settings are wrong for the Walnut, so the built-in compasses will not calibrate. |
| SERIAL5 | Not available on Rev 1.2. Use TELEM1, TELEM2, GPS1 or GPS2. |
| No servo rail voltage reading | The firmware cannot show the servo rail voltage |
| No IMU heater | No temperature control of the IMUs |
| DSM | DSM satellite receivers are not supported; use PPM or SBUS on the RC row of the servo header |
| ESD protection only on USB | Handle with care; ground yourself before touching connectors |

## 14. Contact

WTech Avionics. For support, open an issue at <https://github.com/WT-Avi/Walnut-Block1-Firmware/issues>. Issues there are public, so leave out anything private.
