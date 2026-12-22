# WREN C5 beginner’s guide

WREN C5 is a controller for compatible low-voltage linear actuators. An actuator moves in and out to raise a footrest, adjust a bed, open a vent or tilt a solar panel. WREN receives a movement request, drives the actuator and reports board status.

![WREN C5 system diagram showing the controller, an Android phone over Bluetooth, Home Assistant over Wi-Fi, and wired integration options](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Images/wren-c5-home-integration-diagram.png)

## Three ways to control it

- **Wired handset.** Keep the original controls where the equipment and wiring are compatible.
- **Android nearby.** Connect the [WREN C5 Home app](WREN-C5-Android-Apps) directly over Bluetooth to move the actuator, check board status and set up Wi-Fi.
- **Home Assistant over Wi-Fi.** After joining the board to your network, add the discovered ESPHome device in [Home Assistant](WREN-C5-Home-Assistant). The standard Home firmware supports this through the Home Assistant interface without writing YAML.

For wired integrations, see [RS485 Control](RS485-Control) and the [proposed DMX512 profile](DMX-Control).

## Find your project

| Project | Example | Read first |
| --- | --- | --- |
| Reclining chair | Control a compatible backrest or footrest. | [Recliner connectors](Electric-Recliner-Chair-Connector) |
| Adjustable bed | Adjust a compatible bed section. | [Electric bed compatibility](Electrically-Adjustable-Bed) |
| Vent | Open and close a vent with a suitable actuator. | [Vent control](Vent-Control) |
| Solar panel | Tilt a panel on a suitable mounting frame. | [Solar panel control](Solar-Panel-Control) |

Before connecting anything, check the actuator, supply and connectors against the project guide. Start with the [WREN C5 Home setup](WREN-C5-Home) and [bench safety checks](Bench-Safety-Circuit-Testing).

[Firmware features and fault indicators](WREN-C5-Firmware) · [Firmware updates](WREN-C5-Home-Firmware-Updates)
