# APDS-9900 Proximity Sensor with ESP32-C3 and MicroPython

This project uses an APDS-9900 optical proximity sensor with an ESP32-C3 Super Mini to detect nearby objects and control the board's built-in LED. The sensor communicates over I2C, while MicroPython handles measurements and LED switching.

## Project description

The APDS-9900 combines proximity and ambient-light sensing. This demonstration focuses on **proximity detection**, not gesture recognition. An object approaching the sensor increases its reported proximity value; the ESP32-C3 turns on its onboard LED when that value exceeds a threshold.

## Necessary materials and software

- APDS-9900 sensor module
- ESP32-C3 Super Mini development board
- Breadboard (400 or 800 tie points) and jumper wires
- USB cable and computer
- MicroPython firmware for ESP32-C3
- Thonny IDE
- [`apds9900LITE.py`](https://github.com/FritzenLab/apds9900-proximity-sensor-micropython/blob/main/apds9900LITE.py) and [`main.py`](https://github.com/FritzenLab/apds9900-proximity-sensor-micropython/blob/main/main.py)

## Schematic diagram and assembly

Connect the sensor to the ESP32-C3 Super Mini as follows:

| APDS-9900 | ESP32-C3 Super Mini |
| --- | --- |
| VCC | 3.3 V |
| GND | GND |
| SDA | GPIO6 (D4) |
| SCL | GPIO7 (D5) |

The example controls the board's built-in, active-low LED through GPIO8.

![APDS-9900 and ESP32-C3 wiring diagram](apds-9900-esp32.png)

## Firmware

The firmware is written in MicroPython. Copy `apds9900LITE.py` and `main.py` to the ESP32-C3 using Thonny.

The I2C interface is configured with:

```python
from machine import I2C, Pin

i2c = I2C(0, scl=Pin(7), sda=Pin(6), freq=400_000)
```

The application initializes the APDS-9900 library, enables proximity sensing, and reads the sensor every 25 ms. A reading greater than **110** turns the onboard LED on; lower readings turn it off. Because the onboard LED is active-low, writing `0` turns it on.

The sensor library was adapted from a MicroPython implementation originally intended for the APDS-9960.

## Software

Thonny provides the editor, MicroPython shell, and file transfer interface. Running `main.py` on the ESP32-C3 prints the proximity values in the Thonny shell.

## Building details

The sensor and microcontroller are connected on a breadboard, with USB providing power and communication to the computer.

![APDS-9900 breadboard assembly](1742161714509.jpg)

## Testing details

The documented MicroPython test reports proximity values between **0 and 1023**. With no object nearby, readings were approximately **20–40**; very close objects produced values approaching **1023**. The LED threshold was set to **110**.

An earlier Arduino-library experiment produced unstable proximity readings, although ambient-light readings worked. The MicroPython implementation described here is the later working proximity demonstration.

![APDS-9900 proximity test](1742161714518.jpg)

## References

- [FritzenLab: APDS-9900 proximity sensor with MicroPython](https://fritzenlab.net/2025/03/16/apds-9900-proximity-sensor-with-micropython/)
- [Project source code on GitHub](https://github.com/FritzenLab/apds9900-proximity-sensor-micropython)
- [APDS-9900 datasheet](https://docs.broadcom.com/doc/AV02-2867EN)
- [Earlier Arduino sensor library](https://github.com/suculent/APDS9900_Ambient_Light_and_Proximity_Sensor)

## Author

**Clóvis Fritzen | FritzenLab**
