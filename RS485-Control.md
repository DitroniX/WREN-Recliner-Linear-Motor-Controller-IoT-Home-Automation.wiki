# RS485 Control

The WREN C5 has an RS-485 interface for linking two or more boards on a shared bus. In a home cinema, each compatible recliner can keep its own wired controls, while the WREN boards share a communications link for individual or group control when the firmware supports it.

## Connect two or more WREN C5 boards

With the recliners and controllers powered off, locate the screw terminal marked **A**, **GND**, and **B** on each WREN C5. Use a twisted pair for the RS-485 data lines. Connect **A to A** and **B to B** between the first two boards. To add another board, continue that same pair from the second board to the third, keeping A and B consistent along the run.

| Signal | WREN 1 to WREN 2 to WREN 3 |
| --- | --- |
| RS-485 A | A → A → A |
| RS-485 B | B → B → B |

Route the bus as a single run and keep any short branches to a minimum. Where termination is required, check for existing termination and fit it only at the two physical ends of the bus. Check the [WREN schematic diagrams](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams) before deciding how to handle the signal reference or ground for separately powered seats.

## Control a row of home cinema recliners

Fit one WREN C5 per compatible seat. The A and B pair carries communications between the controllers. Each WREN still connects to its own recliner. Use compatible firmware and matching communication settings on the bus, with a distinct address or channel for each seat if your control setup uses addressing. Test each seat on its own before trying group control.

![Three home cinema recliners with one WREN C5 controller per seat, linked over RS-485](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-home-cinema-rounded.svg)

For integration examples, see [Home Assistant and ESPHome](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Home-Assistant-and-ESPHome) and the [WREN FAQ](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/FAQ).
