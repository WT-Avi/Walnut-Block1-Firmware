# Upgrading from the legacy firmware

Early Walnut Block1 boards were supplied with legacy firmware that was not made for the Walnut. The Walnut's two built-in compasses do not calibrate correctly with it. The Walnut Block1 firmware fixes this, and we ask all Rev 1.2 users to install it.

## What you need

- A computer with Mission Planner or QGroundControl
- A USB-C cable
- The firmware file for your aircraft, from the [Releases page](https://github.com/WT-Avi/Walnut-Block1-Firmware/releases)
- Room to turn the aircraft around in every direction

**Install the same vehicle type you have now** (Plane to Plane, or Copter to Copter). Changing the vehicle type resets all your settings.

## 1. Save your settings

1. Remove the propellers, or make the engine safe.
2. Connect the board, open the full parameter list and save it to a file. Keep this file.
3. Press **Disconnect**. Unplug the flight battery and leave only the USB cable in.

## 2. Load the Walnut firmware

> [!WARNING]
> Do not use the automatic firmware buttons. They install the wrong firmware, which undoes this fix.

**Mission Planner**

1. Select the board's COM port at the top right. Do not press Connect.
2. Open **Setup > Install Firmware** and click **Load custom firmware**. If you cannot see it, go to **Config > Planner** and set **Layout** to **Advanced**.
3. Choose the Walnut `.apj` file and follow the messages on screen.
4. Wait for **Upload Done**, then a few seconds more, and press **Connect**.

**QGroundControl** (desktop version)

1. Open **Vehicle Setup > Firmware** and follow the messages to connect or replug the board.
2. Choose your own file instead of a listed version. In newer versions, select **Local file**, then **Choose file**. In older versions, choose ArduPilot, tick **Advanced settings** and pick **Custom firmware file**.
3. Choose the Walnut `.apj` file and wait until the board restarts and reconnects.

After connecting, the messages should show **Walnut-Block1**.

## 3. Check your settings

Compare the settings now on the board with the file you saved. Most should be the same, but check these:

| Setting | What to do |
|---|---|
| `BATT_MONITOR` and the other `BATT_` settings | The Walnut default is `4`, for an analog power module on POWER1. If you use a CAN power module, set it to `8`. Check the voltage and current against a meter. |
| `COMPASS_ORIENT`, `COMPASS_ORIENT2`, `COMPASS_ORIENT3` | If you changed these to work around the old compass problem, set them back to `0` for the two built-in compasses. |
| `COMPASS_EXTERNAL`, `COMPASS_EXTERN2`, `COMPASS_EXTERN3` | The two built-in compasses should be `0` (not external). |
| `BRD_HEAT_` settings | These are gone because the Walnut has no heater. You can ignore them in your old file. |

Do not load the whole old file back onto the board. It would bring back the old compass settings.

## 4. Calibrate the compasses

1. Turn on all the compasses you use and start the compass calibration.
2. Keep away from metal, and turn the aircraft through every direction until each compass shows success.
3. Reboot the board.
4. Check that the heading matches a known direction.
5. Check that the aircraft reads level when it is level. Redo the accelerometer calibration only if it does not.

## 5. Before you fly

Do your full ground checks: control surface or motor directions, radio, failsafes, battery readings and pre-arm messages.

**If anything does not look right, do not fly.** Open an issue on our [Issues page](https://github.com/WT-Avi/Walnut-Block1-Firmware/issues) and tell us what you see. Issues are public, so please do not post private details there. We may ask for the settings file you saved in step 1.
