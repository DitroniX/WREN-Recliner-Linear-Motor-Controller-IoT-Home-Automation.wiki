The WREN C5 uses I2C for communication between the ESP32-C5 and several components on the board. The components share two signal lines, SDA on **GPIO 2** for data and SCL on **GPIO 3** for the clock. Each device has an address, so the firmware can select the component it needs to read or configure.

The GPIO expander gives the controller additional pins, the temperature sensor reports the board temperature, and the EEPROM provides storage that retains data when power is removed. The addresses below identify those components in firmware and help when checking the bus during board bring-up.

Address | Device

- 0x21 | TCA6408A GPIO Expander
- 0x4A | TMP102 Temperature Sensor
- 0x50 | EEPROM 24C64 (64K (8192x8)
- 0x58 | EEPROM / Reserved configuration storage

## Related wiki pages

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware)

[GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html) · [TCA6408A GPIO expander](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/TCA6408A-GPIO-Expander.html) · [Schematic diagrams](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Schematic-Diagrams.html)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
