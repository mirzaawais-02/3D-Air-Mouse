# Wiring and power notes

## Signal wiring

| Module pin | Connect to | Notes |
|---|---|---|
| MPU6050 VCC | ESP32-C3 3V3 | Do not use 5 V for this build. |
| MPU6050 GND | ESP32-C3 GND | Common ground is mandatory. |
| MPU6050 SDA | GPIO4 | I²C data. |
| MPU6050 SCL | GPIO5 | I²C clock. |
| Left switch terminal 1 | GPIO6 | Firmware uses `INPUT_PULLUP`. |
| Left switch terminal 2 | GND | Pressed reads LOW. |
| Right switch terminal 1 | GPIO7 | Firmware uses `INPUT_PULLUP`. |
| Right switch terminal 2 | GND | Pressed reads LOW. |

No external pull-down is needed for the two switches because internal pull-ups are enabled. Do not wire the switches to 3.3 V; wire them from the GPIO to GND.

## Why not the original GPIO8/GPIO9 I²C choice?

Those pins are available for peripheral use after boot on many boards, but they are also strapping-related pins on the ESP32-C3; GPIO8 may also be connected to an onboard LED and GPIO9 is commonly the BOOT pin. A peripheral or switch that pulls a strap pin to the wrong level during reset can interfere with boot/programming. This design remaps I²C to GPIO4/GPIO5 and buttons to GPIO6/GPIO7. Check your exact board's schematic because Super Mini clones differ.

## Power — prototype first

For first bring-up, power the ESP32-C3 from USB and let its 3V3 regulator power the MPU6050. This avoids battery charging and regulator issues while firmware is being debugged.

For a later wearable battery version:

- Use a protected single-cell Li-Po battery.
- Use a regulator designed to supply a stable 3.3 V across the full battery range and enough peak current for ESP32 BLE radio bursts.
- Feed the regulated 3.3 V rail into the board's 3V3 input only if the board documentation confirms that pin is an input and you understand that USB/regulator back-feed is prevented. Otherwise design a proper power mux.
- Use a charger with load sharing / power-path management if the device must run while charging.
- Do not connect a 3.7 V Li-Po directly to 3V3. A fully charged cell is about 4.2 V.
- Do not connect a 5 V boost output to the 3V3 pin. If using a 5 V boost, it must feed a board's documented 5 V input and must not be connected simultaneously to USB without power-path/ideal-diode protection.

The battery, charger, and regulator are not included as an assumed finished circuit because the exact battery and charger module have not been selected/verified yet.
