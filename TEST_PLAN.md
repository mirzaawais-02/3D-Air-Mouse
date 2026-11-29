# Bring-up and test plan

## Stage 1 — board and sensor only

1. Leave battery disconnected. Power the ESP32-C3 by USB.
2. Wire MPU6050 VCC=3V3, GND=GND, SDA=GPIO4, SCL=GPIO5.
3. Upload the firmware with USB CDC On Boot enabled.
4. Keep the board still for the startup gyro calibration.
5. Open the dashboard on localhost and click Connect USB. Close Arduino Serial Monitor first.
6. Confirm the panel reports MPU6050 OK and that pitch/roll values respond when tilted.

If the sensor is not detected, check GND, 3.3 V, SDA/SCL orientation, the breakout address (0x68 vs 0x69), and whether the breakout has pull-ups to 3.3 V.

## Stage 2 — physical buttons

1. Connect a normally-open switch between GPIO6 and GND.
2. Connect the second switch between GPIO7 and GND.
3. Reboot and check the dashboard's left/right indicators.

## Stage 3 — BLE HID pairing

1. Open Windows Settings → Bluetooth & devices.
2. Add Bluetooth device and select AirMouse Ring.
3. Confirm the dashboard reports BLE PAIRED.
4. Move the sensor slowly; confirm the Windows pointer moves.
5. Press S1 and S2; confirm left and right click.

If Windows cached an old HID descriptor, remove the device from Bluetooth settings and pair again.

## Stage 4 — tuning

Adjust POINTER_SENSITIVITY in small increments. If the pointer drifts while stationary, repeat gyro calibration with the ring still and increase GYRO_DEADZONE_DPS slightly. MPU6050 yaw integration drifts over time because there is no magnetometer; relative mouse control uses gyro rate and is the intended mode.

## Acceptance checklist

- [ ] MPU6050 detected on I²C.
- [ ] Dashboard receives JSON telemetry over USB CDC.
- [ ] BLE mouse pairs with Windows.
- [ ] Tilt produces relative pointer movement.
- [ ] S1 produces left click.
- [ ] S2 produces right click.
- [ ] No false BLE-connected state is shown when hardware is absent.
- [ ] Battery/regulator system is validated separately before wearable operation.
