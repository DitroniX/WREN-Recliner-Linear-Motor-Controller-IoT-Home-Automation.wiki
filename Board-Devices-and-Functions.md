# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/3f476218b723511bb9de1ce93e1d4246f8f0829b/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.pdf?v=5e013d3396f12ea1" target="_blank" rel="noopener noreferrer">Printable PDF — WREN C5 — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/3f476218b723511bb9de1ce93e1d4246f8f0829b/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.png?v=36b53b7811cbc898" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/3f476218b723511bb9de1ce93e1d4246f8f0829b/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.png?v=36b53b7811cbc898" alt="WREN C5 board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **WREN C5**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **WREN ESP32C5 1.2611.105 Schematic.pdf** (1 sheet).

This reference covers WREN C5, not the original WREN 12S. The L6205 drivers, GPIO expander, enable signals, and SFLAG/control logic must be considered together by the firmware. Existing handset input handling is separate from remote-control transport.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C5 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C5 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| L6205 motor-driver circuits | Drive the chair motor channels using the firmware direction and enable signals. | GPIO direction/enable control through the documented board logic; motor sequencing belongs in the application |
| TCA6408A GPIO expander | Adds register-controlled GPIO used by the board output and control circuits. | I2C; TCA6408A register access or matching driver |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |
| 74LVC1G97 control logic | Implements the hardware logic shown between the control signals and motor circuitry. | Controlled indirectly by board GPIO; no software library for the gate itself |

## Interface and component references

- [GPIO Pin Matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/GPIO-Pin-Matrix)
- [I2C](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/I2C)
- [RS485 Commands](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/RS485-Commands)
- [RS485 Control](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/RS485-Control)
- [Schematic Diagrams](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams)
- [TCA6408A GPIO Expander](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/TCA6408A-GPIO-Expander)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### WREN ESP32-C5 Basic

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20Basic/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20Basic/README.md)

- `robtillaart/I2C_EEPROM @ ^1.9.4`
- `robtillaart/TCA6408A @ ^0.1.1`
- `sparkfun/SparkFun TMP102 Breakout @ ^1.1.2`

### WREN ESP32-C5 RS_485_Comms_TX_Test

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20RS_485_Comms_TX_Test/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20RS_485_Comms_TX_Test/README.md)

No external `lib_deps` entries are declared in this configuration. Check the source includes and framework for its drivers.

### WREN ESP32-C5 SFLAG Test using ISR

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20SFLAG%20Test%20using%20ISR/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20SFLAG%20Test%20using%20ISR/README.md)

- `robtillaart/I2C_EEPROM @ ^1.9.4`
- `robtillaart/TCA6408A @ ^0.1.1`
- `sparkfun/SparkFun TMP102 Breakout @ ^1.1.2`

### WREN ESP32-C5 SFLAG Test

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20SFLAG%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20SFLAG%20Test/README.md)

- `robtillaart/I2C_EEPROM @ ^1.9.4`
- `robtillaart/TCA6408A @ ^0.1.1`
- `sparkfun/SparkFun TMP102 Breakout @ ^1.1.2`

### WREN ESP32-C5 Scan I2C Bus

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20Scan%20I2C%20Bus/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/PlatformIO/WREN%20ESP32-C5%20Scan%20I2C%20Bus/README.md)

No external `lib_deps` entries are declared in this configuration. Check the source includes and framework for its drivers.

### WREN ESP32-C5 BLE Demo Board

[Build configuration](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/WREN%20C5%20BLE%20Demo/WREN%20ESP32-C5%20BLE%20Demo%20Board/platformio.ini) · [Project README](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Code/WREN%20C5%20BLE%20Demo/WREN%20ESP32-C5%20BLE%20Demo%20Board/README.md)

No external `lib_deps` entries are declared in this configuration. Check the source includes and framework for its drivers.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
