# TCA6408A GPIO expander

The WREN C5 uses the TCA6408A to add eight digital pins. The ESP32-C5 communicates with the expander over the board’s internal I2C bus at address `0x21`. The bus uses **GPIO 2 for SDA** and **GPIO 3 for SCL**. [I2C bus](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/I2C.html)

The firmware uses six expander pins to send enable and direction signals to the two motor driver channels. The other two serve a test point and the amber test LED.

## GPIO assignments

| Expander pin | Board signal | What it does |
| --- | --- | --- |
| P0 | EN_1 | Enables the motor 1 driver channel. |
| P1 | OUT_1A | Selects the motor 1 open direction. |
| P2 | OUT_1B | Selects the motor 1 close direction. |
| P3 | EN_2 | Enables the motor 2 driver channel. |
| P4 | OUT_2A | Selects the motor 2 open direction. |
| P5 | OUT_2B | Selects the motor 2 close direction. |
| P6 | User test point | Brings an expander signal out to a board test point. |
| P7 | Amber test LED | Drives the onboard amber test LED. |

P0 to P7 are pin names on the expander. The ESP32-C5 has its own GPIO assignments for wired-button sensing and motor safety signals. [WREN C5 GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html)

## Firmware references

- [Arduino and PlatformIO code examples](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code)
- [Rob Tillaart’s TCA6408A Arduino library](https://github.com/RobTillaart/TCA6408A_RT)
- [WREN C5 Home firmware and ESPHome development setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware) · [Bench safety and lockout](Bench-Safety-Circuit-Testing)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
