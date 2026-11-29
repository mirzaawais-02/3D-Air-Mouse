# AirMouse Ring — upgraded project

This package keeps the original Three.js ring/breadboard studio and adds a real ESP32-C3 firmware path.

## What is included

- `web/index.html` — original 3D studio upgraded with an honest hardware status panel and Web Serial telemetry reader.
- `firmware/AirMouseRing/AirMouseRing.ino` — MPU6050 reader, gyro calibration, complementary pitch/roll estimate, BLE HID mouse movement, debounced physical buttons, and JSON telemetry.
- `docs/WIRING_AND_POWER.md` — pin-by-pin wiring and power safety notes.
- `docs/TEST_PLAN.md` — staged bring-up and troubleshooting.

## Architecture

1. MPU6050 → ESP32-C3 over I²C.
2. ESP32-C3 → Windows as a Bluetooth LE HID mouse. This is the real mouse-control path.
3. ESP32-C3 → browser dashboard over USB CDC serial. This is telemetry only; it does not generate Windows mouse input.

The dashboard starts in **SIMULATION** mode. It only reports USB telemetry after a serial port is selected, and only reports BLE paired after the firmware reports a paired HID link.

## Hardware pin map

| Signal | ESP32-C3 Super Mini | Connection |
|---|---:|---|
| MPU6050 SDA | GPIO4 | SDA |
| MPU6050 SCL | GPIO5 | SCL |
| MPU6050 VCC | 3V3 | 3.3 V only |
| MPU6050 GND | GND | Common ground |
| S1 left click | GPIO6 | Switch between GPIO6 and GND |
| S2 right click | GPIO7 | Switch between GPIO7 and GND |

GPIO4–GPIO7 are used as ordinary GPIO here. This avoids using GPIO8/GPIO9 for I²C; on common C3 Super Mini boards GPIO8/GPIO9 have boot-strapping/LED/BOOT-button roles. Board clones vary, so verify the silkscreen and pinout of your exact board.

## Firmware setup (Arduino IDE)

1. Install Arduino IDE 2.x.
2. In Boards Manager install **esp32 by Espressif Systems**, Arduino-ESP32 **3.x** (the HID library's documented baseline is core 3.x).
3. In Library Manager install **HijelHID** / `HijelHID_BLEMouse` and **NimBLE-Arduino 2.3.8 or newer**.
4. Open `firmware/AirMouseRing/AirMouseRing.ino`.
5. Select **ESP32C3 Dev Module** (or the exact Super Mini board profile if available).
6. Set **USB CDC On Boot = Enabled**. This is needed for the dashboard's USB telemetry stream.
7. Set upload speed to a stable value (e.g. 460800; lower it if upload fails), choose the correct COM port, and upload.
8. Keep the MPU6050 still for the first ~2 seconds after power-up; the firmware calibrates gyro bias during this time.

Library references:
- HijelHID BLE Mouse: https://github.com/HijelHub/HijelHID_BLEMouse
- NimBLE-Arduino: https://github.com/h2zero/NimBLE-Arduino
- Espressif Arduino core: https://github.com/espressif/arduino-esp32

## Dashboard setup (Windows / Chrome or Edge)

1. The existing 3D page still loads Tailwind CSS and Three.js from their CDNs, so keep internet access enabled for those assets. Open `web/index.html` in Chrome or Edge. If Web Serial is blocked for a `file://` page, use the included local server:
   - Install Node.js LTS.
   - Open PowerShell in this project folder.
   - Run `npx http-server web -p 8080` (first run may download the small server package).
   - Visit `http://localhost:8080`.
2. Connect the ESP32-C3 by USB.
3. Click **Connect USB**, choose the ESP32 COM port, and allow access. Close Arduino Serial Monitor first; only one program can own the port at a time.
4. The panel should show MPU6050 OK and live pitch/roll/gyro data.
5. In Windows Settings → Bluetooth & devices → Add device → Bluetooth, pair **AirMouse Ring**.
6. After pairing, the dashboard should show **BLE PAIRED**. Move the ring to move the Windows pointer; press the two physical buttons for left/right click.

The web dashboard's on-screen SIM buttons are deliberately simulation-only. They do not inject mouse input into Windows.

## Tuning

In the firmware `Config` section:
- `POINTER_SENSITIVITY` adjusts cursor speed.
- `GYRO_DEADZONE_DPS` reduces drift/noise near rest.
- `SAMPLE_PERIOD_US` controls sample period (10000 = 100 Hz).

The MPU6050 has no magnetometer. Integrated yaw angle will drift; the actual mouse uses relative gyro-rate movement, not absolute yaw heading. Recalibrate by power-cycling while the ring is stationary.

## Important limitations

- I have generated and statically checked the project files, but the firmware has not been compiled or tested on your physical board in this environment. Real validation requires your exact ESP32-C3 Super Mini, MPU6050 breakout, installed library versions, and Windows Bluetooth pairing.
- MPU6050 modules vary. Power the breakout from 3.3 V for this build; ensure I²C pull-ups go to 3.3 V, not 5 V.
- Do not connect a bare Li-Po cell directly to the ESP32-C3 3V3 pin. A Li-Po varies up to 4.2 V when full. Use a suitable regulated 3.3 V buck/boost supply with battery protection and a proper power-path charger, or run from USB during prototype testing.
- A basic TP4056 board is a charger, not a complete power-path solution. Do not assume it can safely charge the cell while the system is running; use a module with load sharing/power-path if simultaneous operation and charging are required.
- If the BLE HID descriptor changes after pairing, remove “AirMouse Ring” from Windows Bluetooth devices and pair it again.
