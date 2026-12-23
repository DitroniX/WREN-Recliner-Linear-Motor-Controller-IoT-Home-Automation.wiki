# WREN | ESP32-C5 Recliner Linear Motor Controller | IoT Home Automation

<!-- ditronix-project-overview -->
WREN C5 controls one or two compatible low-voltage DC linear actuators, adding connected control while retaining the original buttons and wired handsets on compatible equipment.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/) · [Home Assistant](https://docs.ditronix.net/projects/wren/Home-Assistant-and-ESPHome) · [FAQ](https://docs.ditronix.net/projects/wren/FAQ) · [Board updates](https://docs.ditronix.net/projects/wren/Updates) · [Discussions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Controller | ESP32-C5 with wireless connectivity. |
| Motor outputs | Two independently reversing motor-output stages. |
| Local control | Connections for compatible existing handset and button controls. |
| Monitoring | Hardware safety monitor and alert, plus board and supply monitoring. |
| Integration | Bluetooth control examples, Home Assistant/ESPHome and RS-485. |
<!-- /ditronix-project-at-a-glance -->

[WREN C5 beginner’s guide](WREN-C5-Beginners-Guide) · [Compare the Android apps](WREN-C5-Android-Apps)

Start with [WREN C5 Home](https://ditronix.github.io/projects/wren/WREN-C5-Home) for Android and Home Assistant setup, or see the [BLE Demo and Home feature comparison](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code#ble-demo-and-home-feature-comparison).



[WREN C5 Product Overview and A4 brochure](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Product-Overview)

## Updates

[Read the WREN C5 updates](Updates).

[![Android testers wanted for WREN C5 Home. Scan the QR code to download on Google Play.](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-home-android-testers-strip.png)](WREN-C5-Home-Android-Early-Access)

- **Fit a board or choose an actuator** · [Recliner connector](https://ditronix.github.io/projects/wren/Electric-Recliner-Chair-Connector) · [Electrically adjustable bed](https://ditronix.github.io/projects/wren/Electrically-Adjustable-Bed) · [DIN wiring](https://ditronix.github.io/projects/wren/WREN-DIN-Connections) · [Linear Motors](https://ditronix.github.io/projects/wren/Linear-Motors) · [Linear Motor Kit](https://ditronix.github.io/projects/wren/Linear-Motor-Kit)
- **Link boards** · [RS485 Control](https://ditronix.github.io/projects/wren/RS485-Control) · [DMX proposal](https://ditronix.github.io/projects/wren/DMX-Control)
- **Develop or troubleshoot** · [Arduino IDE](https://ditronix.github.io/projects/wren/Arduino-IDE) · [PlatformIO](https://ditronix.github.io/projects/wren/PlatformIO-ESP32-C5) · [Serial monitor](https://ditronix.github.io/projects/wren/COM-Serial-Port-Monitor) · [GPIO pin matrix](https://ditronix.github.io/projects/wren/GPIO-Pin-Matrix) · [I2C](https://ditronix.github.io/projects/wren/I2C) · [GPIO expander](https://ditronix.github.io/projects/wren/TCA6408A-GPIO-Expander) · [Schematics](https://ditronix.github.io/projects/wren/Schematic-Diagrams) · [Bench safety testing](https://ditronix.github.io/projects/wren/Bench-Safety-Circuit-Testing)

![WREN Board](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Images/WREN%20-%20Board.png)

### Add smart control to a single recliner

WREN C5 plugs in line with a compatible electric recliner. Keep using the original wired controls and add phone or voice control through a Home Assistant and ESPHome setup.

![Before and after: a wired recliner control, with WREN C5 added inline for phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-plug-and-play-rounded.svg)

### Connect a row of home cinema recliners

For a home cinema, fit one WREN C5 per compatible seat. Link the controllers over RS-485 to bring the row into your automation setup while keeping the original controls at each seat.

![Three home cinema recliners, each with its own WREN C5 controller, linked over RS-485](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-home-cinema-rounded.svg)

### Add smart control to an electric adjustable bed

On a compatible electric adjustable bed, WREN C5 can add control through Home Assistant and ESPHome, including voice control through a configured voice assistant. The original handset continues to work as before.

Before connecting, confirm the number and types of low-voltage DC motors, verify that the control interface uses low-voltage DC only, and check the connector and pinout. The bed may use a 5-pin DIN, an 8-pin DIN, or another connector.

![WREN C5 electric bed control with the original handset, Home Assistant, ESPHome, voice control, and a compatibility checklist](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-electric-bed-compatibility-rounded.svg)

### Automate greenhouse roof vents

For a home or farm greenhouse, WREN C5 can drive a compatible low-voltage DC linear actuator to open and close a roof vent. With a temperature sensor and a configured Home Assistant and ESPHome setup, the vent can open as the greenhouse warms and close when it cools. You can also operate the vent from your phone or through a configured voice assistant.

For multiple vents, use a WREN C5 at each vent. Link the controllers over RS-485 for a wired installation, or connect them over 2.4 GHz or 5 GHz Wi-Fi and coordinate them through Home Assistant.

Before installation, check that the actuator voltage and current suit the controller and that its stroke and force suit the vent.

[Read the Vent Control guide](Vent-Control)

![A WREN C5 and linear actuator open a greenhouse roof vent, with automatic, phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-greenhouse-ventilation-rounded.svg)

### Adjust solar-panel tilt

WREN C5 can control a compatible low-voltage DC linear actuator to adjust the angle of a hinged solar-panel frame. A configured Home Assistant and ESPHome setup can provide scheduled tilt adjustments, phone control and voice commands. Multiple controllers can communicate over RS-485 or be coordinated through Home Assistant over 2.4 GHz or 5 GHz Wi-Fi.

The illustration shows two actuators lifting the free edge of one rigid panel frame, with the fixed hinges on the opposite edge. A two-actuator mechanism needs suitable position feedback and coordinated motion to keep the frame aligned. This application requires an appropriate control design and configuration.

Check the actuator voltage, current, stroke and force against the controller and mounting system. The frame, hinges and fixings must suit the panels and expected wind loads, with suitable travel limits and a defined safe position.

[Read the Solar Panel Control guide](Solar-Panel-Control)

![WREN C5 solar-panel tilting concept with two linear actuators lifting a rigid frame about fixed front hinges](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-solar-panel-tilting-rounded.svg)


[See how to link WREN C5 controllers over RS-485](https://ditronix.github.io/projects/wren/RS485-Control)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Firmware functions and safety](WREN-C5-Firmware) · [Home Assistant setup](WREN-C5-Home-Assistant)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.


[Graphical board diagram and printable PDF](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams)
