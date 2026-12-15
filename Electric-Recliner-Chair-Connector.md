# Electric recliner chair connector

Keep using the controls you already know. On a compatible electric recliner, the original side buttons and wired handset work as before. WREN C5 Home adds direct Bluetooth control from Android and optional home automation through Home Assistant, including voice control when configured. [WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html)

The complete WREN C5 Home unit plugs in between the two halves of the existing **5-pin DIN connector** underneath the chair.

![Typical Electric Chair Connector](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/Typical%20Electric%20Chair%20Connector.png)

## Fit WREN C5 Home inline

1. Disconnect the chair from mains power. If it has a battery pack, disconnect that too before unplugging or reconnecting the DIN connector.
2. Locate the matching plug and socket underneath the chair. Check the voltage and pinout against the WREN wiring diagram before connecting. A matching connector shape alone does not establish compatibility.
3. Separate the plug and socket, then plug WREN C5 Home into the gap. Align each keyed connector and seat it without forcing it. Route the cables clear of the chair’s moving parts.
4. Reconnect power. With the chair’s travel area clear, check the original controls and verify that each motor moves in the expected direction and stops when you release the button.

![Before and after: a wired recliner control, with WREN C5 added inline for phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-plug-and-play-rounded.svg)

## What the connector carries

The chair’s power supply feeds low-voltage DC to WREN through the connector. The connector also carries the signals from the original chair buttons or wired handset. WREN reads those signals and drives one or two motors, depending on the chair. On a two-motor recliner, one motor might move the backrest and the other the footrest.

To remove WREN, disconnect power again, unplug the unit and reconnect the chair’s original plug and socket.

[WREN DIN wiring and pinout](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-DIN-Connections.html) · [Linear Motor Kit](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Linear-Motor-Kit.html) · [WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Bench safety and lockout](Bench-Safety-Circuit-Testing) · [Firmware functions and safety](WREN-C5-Firmware)
