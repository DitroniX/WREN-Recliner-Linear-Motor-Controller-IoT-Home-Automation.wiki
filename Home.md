# WREN | ESP32-C5 Recliner Linear Motor Controller | IoT Home Automation

Start with [WREN C5 Home](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home) for Android and Home Assistant setup, or see the [BLE Demo and Home feature comparison](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code#ble-demo-and-home-feature-comparison).

[WREN C5 Product Overview and A4 brochure](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Product-Overview)

## Updates

- **8 December 2026 · Home Assistant firmware updates.** WREN C5 Home **1.2612.2** adds over-the-air firmware updates. The board checks automatically over Wi-Fi. Select **Update** under **WREN C5 Home Firmware** to install an available release. [Update guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Home-Assistant-and-ESPHome#firmware-update-options) · [Home Assistant update screenshot](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-home-firmware-update-available.png)

## Find a guide

- **Set up WREN C5 Home** · [Home quick start](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home) · [Home Assistant and ESPHome](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Home-Assistant-and-ESPHome) · [Firmware update options](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Home-Assistant-and-ESPHome#firmware-update-options) · [FAQ](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/FAQ) · [Bluetooth setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Bluetooth) · [Board Wi-Fi setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Wi-Fi) · [Firmware update guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Firmware-Updates) · [Bluetooth setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Bluetooth) · [Board Wi-Fi setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Wi-Fi) · [Firmware updates](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home-Firmware-Updates)
- **Fit a board or choose an actuator** · [Recliner connector](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Electric-Recliner-Chair-Connector) · [Electrically adjustable bed](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Electrically-Adjustable-Bed) · [DIN wiring](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-DIN-Connections) · [Linear Motors](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Linear-Motors) · [Linear Motor Kit](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Linear-Motor-Kit)
- **Link boards** · [RS485 Control](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/RS485-Control) · [DMX proposal](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/DMX-Control)
- **Develop or troubleshoot** · [Arduino IDE](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Arduino-IDE) · [PlatformIO](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/PlatformIO-ESP32%E2%80%90C5) · [Serial monitor](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/COM-Serial-Port-Monitor) · [GPIO pin matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/GPIO-Pin-Matrix) · [I2C](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/I2C) · [GPIO expander](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/TCA6408A-GPIO-Expander) · [Schematics](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams) · [Bench safety testing](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Bench-Safety-Circuit-Testing)

![WREN Board](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20-%20Board.png)

### Add smart control to a single recliner

WREN C5 plugs in line with a compatible electric recliner. Keep using the original wired controls and add phone or voice control through a Home Assistant and ESPHome setup.

![Before and after: a wired recliner control, with WREN C5 added inline for phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-plug-and-play-rounded.svg)

### Connect a row of home cinema recliners

For a home cinema, fit one WREN C5 per compatible seat. Link the controllers over RS-485 to bring the row into your automation setup while keeping the original controls at each seat.

![Three home cinema recliners, each with its own WREN C5 controller, linked over RS-485](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-home-cinema-rounded.svg)

### Add smart control to an electric adjustable bed

On a compatible electric adjustable bed, WREN C5 can add control through Home Assistant and ESPHome, including voice control through a configured voice assistant. The original handset continues to work as before.

Before connecting, confirm the number and types of low-voltage DC motors, verify that the control interface uses low-voltage DC only, and check the connector and pinout. The bed may use a 5-pin DIN, an 8-pin DIN, or another connector.

![WREN C5 electric bed control with the original handset, Home Assistant, ESPHome, voice control, and a compatibility checklist](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-electric-bed-compatibility-rounded.svg)

### Automate greenhouse roof vents

For a home or farm greenhouse, WREN C5 can drive a compatible low-voltage DC linear actuator to open and close a roof vent. With a temperature sensor and a configured Home Assistant and ESPHome setup, the vent can open as the greenhouse warms and close when it cools. You can also operate the vent from your phone or through a configured voice assistant.

For multiple vents, use a WREN C5 at each vent. Link the controllers over RS-485 for a wired installation, or connect them over 2.4 GHz or 5 GHz Wi-Fi and coordinate them through Home Assistant.

Before installation, check that the actuator voltage and current suit the controller and that its stroke and force suit the vent.

![A WREN C5 and linear actuator open a greenhouse roof vent, with automatic, phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-greenhouse-ventilation-rounded.svg)

### Adjust solar-panel tilt

WREN C5 can control a compatible low-voltage DC linear actuator to adjust the angle of a hinged solar-panel frame. A configured Home Assistant and ESPHome setup can provide scheduled tilt adjustments, phone control and voice commands. Multiple controllers can communicate over RS-485 or be coordinated through Home Assistant over 2.4 GHz or 5 GHz Wi-Fi.

The illustration shows two actuators lifting the free edge of one rigid panel frame, with the fixed hinges on the opposite edge. A two-actuator mechanism needs suitable position feedback and coordinated motion to keep the frame aligned. This application requires an appropriate control design and configuration.

Check the actuator voltage, current, stroke and force against the controller and mounting system. The frame, hinges and fixings must suit the panels and expected wind loads, with suitable travel limits and a defined safe position.

![WREN C5 solar-panel tilting concept with two linear actuators lifting a rigid frame about fixed front hinges](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-solar-panel-tilting-rounded.svg)


[See how to link WREN C5 controllers over RS-485](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/RS485-Control)
