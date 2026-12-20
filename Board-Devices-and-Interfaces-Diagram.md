# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams) provide the component-level wiring.

## WREN C5 — 1.2611.105

<a href="https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — WREN C5 — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2.png" alt="WREN C5 board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Two L6205 bridges drive independent motors.
- TCA6408A + 74LVC1G97 participate in control.
- Motor rail and regulated 3.3 V are separate.

Schematic source: **WREN ESP32C5 1.2611.105.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 153 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/Diagrams/wren-Board-Devices-and-Interfaces-1.2611.105-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| U1 | L6205 | 1 | GPIO, analogue, and local control |
| JP2 | PINHD-1X6-CABLE | 1 | GPIO, analogue, and local control |
| C14 | 10n 16V | 1 | Supporting circuitry and interconnect |
| R13 | 100R | 1 | Supporting circuitry and interconnect |
| C13 | 220n 63V | 1 | Supporting circuitry and interconnect |
| C1 | 100n 100V | 1 | Supporting circuitry and interconnect |
| EN1 | TP | 1 | I²C devices |
| EN2 | TP | 1 | I²C devices |
| ADC_DCV | TP | 1 | Controller and host |
| FB1 | FB 230mR | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| F2 | 6A/63V/SB/10S | 1 | Supporting circuitry and interconnect |
| P24V | TP | 1 | Supporting circuitry and interconnect |
| P24V_DVR | TP | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Controller and host |
| C12 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C6 | 5n6 | 1 | GPIO, analogue, and local control |
| R1 | 124K | 1 | Controller and host |
| RV1 | VARISTOR-40V | 1 | Supporting circuitry and interconnect |
| U2 | L6205 | 1 | GPIO, analogue, and local control |
| C17 | 10n 16V | 1 | Supporting circuitry and interconnect |
| R14 | 100R | 1 | Supporting circuitry and interconnect |
| C16 | 220n 63V | 1 | Supporting circuitry and interconnect |
| C15 | 100n 100V | 1 | Supporting circuitry and interconnect |
| H1 | DNP | 1 | Supporting circuitry and interconnect |
| H3 | DNP | 1 | Supporting circuitry and interconnect |
| H4 | DNP | 1 | Supporting circuitry and interconnect |
| H2 | DNP | 1 | Supporting circuitry and interconnect |
| C7 | 5n6 | 1 | GPIO, analogue, and local control |
| SFLAG | TP | 1 | Controller and host |
| U8 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R35 | 49K9 | 1 | Supporting circuitry and interconnect |
| R41 | 16K2 | 1 | Supporting circuitry and interconnect |
| C39 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D23 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| C38 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R40 | 49K9 | 1 | Supporting circuitry and interconnect |
| C40 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C41 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D20 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| R39 | 124K | 1 | Supporting circuitry and interconnect |
| R38 | 49K9 | 1 | Supporting circuitry and interconnect |
| D22 | Green | 1 | Supporting circuitry and interconnect |
| C35 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C36 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C37 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C34 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C43 | 22u 10V | 1 | Supporting circuitry and interconnect |
| VBUS | TP | 1 | Supporting circuitry and interconnect |
| 3V1 | 3V3 | 1 | Supporting circuitry and interconnect |
| C42 | 22u 10V | 1 | Supporting circuitry and interconnect |
| U7 | P24C64C | 1 | I²C devices |
| C32 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C33 | 22u 10V | 1 | Supporting circuitry and interconnect |
| R27 | 5K1 | 1 | Controller and host |
| R28 | 5K1 | 1 | Controller and host |
| R30 | 5K1 | 1 | I²C devices |
| R31 | 5K1 | 1 | I²C devices |
| R15 | 124K | 1 | GPIO, analogue, and local control |
| R16 | 124K | 1 | GPIO, analogue, and local control |
| R18 | 124K | 1 | GPIO, analogue, and local control |
| C24 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C23 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U4 | ESP32-C5-WROOM-1-N8R8 | 1 | Controller and host |
| D18 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| J1 | TYPE C | 1 | Serial interfaces and programming |
| R36 | 5K1 | 1 | Supporting circuitry and interconnect |
| R37 | 5K1 | 1 | Supporting circuitry and interconnect |
| U10 | UMH3N | 1 | Serial interfaces and programming |
| U9 | CH343P | 1 | Serial interfaces and programming |
| C30 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C29 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C27 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C28 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C21 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C20 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U5 | TCA6408A | 1 | I²C devices |
| U3 | CS48505AD | 1 | Serial interfaces and programming |
| R19 | 16K2 | 1 | Supporting circuitry and interconnect |
| R24 | 16K2 | 1 | Supporting circuitry and interconnect |
| R21 | 5K1 | 1 | Supporting circuitry and interconnect |
| R23 | 120R | 1 | Serial interfaces and programming |
| R17 | 5K1 | 1 | Serial interfaces and programming |
| R25 | 5K1 | 1 | Serial interfaces and programming |
| D7 | SM712 | 1 | Serial interfaces and programming |
| JP3 | 2P | 1 | Serial interfaces and programming |
| D11 | Red | 1 | Controller and host |
| D6 | Green | 1 | Controller and host |
| C19 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U11 | TMP102 | 1 | I²C devices |
| C44 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R42 | 5K1 | 1 | Controller and host |
| S1 | TS-1010 | 1 | Controller and host |
| S2 | TS-1010 | 1 | Controller and host |
| D10 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D12 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D14 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D15 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D16 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D17 | 1N4148WT | 1 | GPIO, analogue, and local control |
| D2 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| D4 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| D5 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| D3 | PMEG6010CEJ | 1 | Supporting circuitry and interconnect |
| C18 | 100n 10V | 1 | Controller and host |
| C26 | 100n 10V | 1 | Controller and host |
| TB1 | MX128-3P | 1 | Serial interfaces and programming |
| C8 | 100n 10V | 1 | Controller and host |
| C9 | 100n 10V | 1 | Controller and host |
| C10 | 100n 10V | 1 | Controller and host |
| C11 | 100n 10V | 1 | Controller and host |
| Z1 | BZX584C3V3 | 1 | Controller and host |
| Z2 | BZX584C3V3 | 1 | Controller and host |
| Z3 | BZX584C3V3 | 1 | Controller and host |
| Z4 | BZX584C3V3 | 1 | Controller and host |
| R8 | 5K1 | 1 | Controller and host |
| R9 | 5K1 | 1 | Controller and host |
| R10 | 5K1 | 1 | Controller and host |
| R11 | 5K1 | 1 | Controller and host |
| D1 | Yellow | 1 | Supporting circuitry and interconnect |
| R12 | 16K2 | 1 | GPIO, analogue, and local control |
| U6 | 74LVC1G97 | 1 | GPIO, analogue, and local control |
| R33 | 5K1 | 1 | Controller and host |
| C2 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C3 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C4 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C25 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R32 | 5K1 | 1 | Controller and host |
| D21 | Green | 1 | Supporting circuitry and interconnect |
| R34 | 16K2 | 1 | Supporting circuitry and interconnect |
| D19 | Blue | 1 | Supporting circuitry and interconnect |
| R29 | 16K2 | 1 | Controller and host |
| R3 | 5K1 | 1 | Controller and host |
| C5 | 100n 10V | 1 | Controller and host |
| C22 | 22u 10V | 1 | Supporting circuitry and interconnect |
| R26 | 5K1 | 1 | Supporting circuitry and interconnect |
| P1 | Test | 1 | I²C devices |
| P2 | P6 | 1 | I²C devices |
| D9 | Red | 1 | Supporting circuitry and interconnect |
| R22 | 16K2 | 1 | Controller and host |
| JP1 | PINHD-1X6-CABLE | 1 | Supporting circuitry and interconnect |
| D8 | Yellow | 1 | Controller and host |
| D13 | Yellow | 1 | Supporting circuitry and interconnect |
| R20 | 16K2 | 1 | I²C devices |
| TEST | TP | 1 | Controller and host |
| GND | GND | 1 | Supporting circuitry and interconnect |
| R4 | 5K1 | 1 | Supporting circuitry and interconnect |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| R6 | 5K1 | 1 | Supporting circuitry and interconnect |
| R7 | 5K1 | 1 | Supporting circuitry and interconnect |
| ENX | TP | 1 | GPIO, analogue, and local control |
| C31 | 100n 10V | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Schematic-Diagrams)
- [GPIO Pin Matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/GPIO-Pin-Matrix)
- [I2C](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/I2C)
