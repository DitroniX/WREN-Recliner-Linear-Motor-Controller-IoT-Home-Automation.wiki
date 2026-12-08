# Electrically adjustable bed

WREN C5 Home can add Bluetooth and Home Assistant control to a compatible electrically adjustable bed while keeping its original buttons or wired handset. Depending on the bed, one or two low-voltage DC actuators can raise and lower sections such as the head and foot.

![WREN C5 electric bed control with the original handset, Home Assistant, ESPHome, voice control, and a compatibility checklist](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-electric-bed-compatibility-rounded.svg)

## Check the connector first

Beds may use a **5-pin DIN**, an **8-pin DIN**, or another connector. Check the exact bed model for its pinout, DC supply voltage, motor current, number of actuators, and control signals before fitting WREN. Connector shape and pin count alone do not establish compatibility. A compatible electrical interface may still need a suitable adapter.

## What the connector carries

In a compatible inline setup, the connector can supply low-voltage DC power to WREN and carry signals from the original buttons or handset. WREN reads those signals and controls the supported actuators. Verify which pins carry power and control on your model.

Disconnect mains power and any backup battery before unplugging or reconnecting the bed wiring.

[WREN DIN wiring reference](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-DIN-Connections) · [Electric recliner connector guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Electric-Recliner-Chair-Connector) · [WREN C5 Home setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home)
