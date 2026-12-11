# RS485 Control

[Jump to the RS485 command table](#provisional-wren-rs485-commands)

The WREN C5 has an RS-485 interface for linking two or more boards on a shared bus. In a home cinema, each compatible recliner can keep its own wired controls, while the WREN boards share a communications link for individual or group control when the firmware supports it.

## Enable RS485 from the Android app

Use the **WREN C5 Home** app from Google Play with a board running WREN C5 Home firmware. [Join the closed test](https://play.google.com/apps/testing/net.ditronix.wrenc5home) · [Open the app in Google Play](https://play.google.com/store/apps/details?id=net.ditronix.wrenc5home)

1. Connect to one board over Bluetooth and open **Configuration**.
2. Enter an unused decimal RS485 address from **2 to 126**, then tap **Save**. Set a different address on each board before joining a shared bus.
3. In the **Port** row, select **RS485**. Select **Off** to disable the port. New boards start with the port Off.

<img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-c5-home-port-configuration.png" width="390" alt="WREN C5 Home Configuration with the Port row set to Off, RS485 available, DMX greyed out, and address 3 beside Save">

The capture shows the controls before enabling RS485. The address is saved on the board. On the bench, the RS485 port sent a text `ALIVE` announcement at **9,600 baud, 8N1** when selected. It also announced the new address after an address change while RS485 was active.


## RS485 ALIVE announcement

When **Port** changes to **RS485**, WREN sends a plain-text `ALIVE` line at **9,600 baud, 8N1**, ending in CRLF. The board also queues this announcement at power-up if RS485 is enabled, and after a different address is saved while RS485 is active. It waits for a quiet interval on the bus before sending, so the line is best effort.

These two lines were captured from the same bench board. Its saved RS485 address changed from 05 to 02 while its board ID and MAC addresses stayed the same.

~~~text
WREN C5 C20126 ALIVE addr=05 wifi_mac=10:BD:A3:C2:01:24 ble_mac=10:BD:A3:C2:01:26 fw=1.2612.39 hw=1.2611.105
WREN C5 C20126 ALIVE addr=02 wifi_mac=10:BD:A3:C2:01:24 ble_mac=10:BD:A3:C2:01:26 fw=1.2612.39 hw=1.2611.105
~~~

| Field | Meaning |
| --- | --- |
| `C20126` | Short board ID derived from the Bluetooth MAC address. |
| `addr` | Saved RS485 address, in decimal. Assign each board its own address on a shared bus. |
| `wifi_mac` and `ble_mac` | MAC addresses for the board's Wi-Fi and Bluetooth interfaces. |
| `fw` and `hw` | Firmware version and board hardware revision. |

## Connect two or more WREN C5 boards

With the recliners and controllers powered off, locate the screw terminal marked **A**, **GND**, and **B** on each WREN C5. Use a twisted pair for the RS-485 data lines. Connect **A to A** and **B to B** between the first two boards. To add another board, continue that same pair from the second board to the third, keeping A and B consistent along the run.

| Signal | WREN 1 to WREN 2 to WREN 3 |
| --- | --- |
| RS-485 A | A → A → A |
| RS-485 B | B → B → B |

Route the bus as a single run and keep any short branches to a minimum. Where termination is required, check for existing termination and fit it only at the two physical ends of the bus. Check the [WREN schematic diagrams](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Schematic-Diagrams.html) before deciding how to handle the signal reference or ground for separately powered seats.

## Control a row of home cinema recliners

Fit one WREN C5 per compatible seat. The A and B pair carries communications between the controllers. Each WREN still connects to its own recliner. Use compatible firmware and matching communication settings on the bus, with a distinct address or channel for each seat if your control setup uses addressing. Test each seat on its own before trying group control.

![Three home cinema recliners with one WREN C5 controller per seat, linked over RS-485](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-home-cinema-rounded.svg)

For integration examples, see [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) and the [WREN FAQ](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/FAQ.html).

## Provisional WREN RS485 commands

> Protocol draft. The opcode table describes the proposed coordinator protocol. Linked-chair movement and group control still require implementation and validation.

| Hex | Command | Request payload and effect |
|---|---|---|
| 01 | Identify | Empty. Reply carries factory MAC (6 bytes), capabilities (u16), firmware version and hardware version as length-prefixed UTF-8 strings |
| 02 | Telemetry | Empty. Reply carries fault flags, requested and applied action, motion source, wired button mask, enable feedback mask and link flags (u8 each), then supply mV (u16), signed temperature in centidegrees (i16), and uptime seconds (u32). Unavailable readings use FFFF hex and 8000 hex respectively |
| 03 | Read name | Empty. Reply carries length-prefixed device name |
| 04 | Set name | Length-prefixed UTF-8 name up to 20 bytes. Empty clears. Unicast administrative operation |
| 05 | Read groups | Empty. Reply carries 64-bit membership |
| 06 | Set groups | 64-bit membership. Unicast administrative operation |
| 07 | Begin epoch | Fresh nonzero epoch (u32), unicast. Cancels old motion and installs the epoch for this chair. Required before motion after chair or coordinator boot |
| 10 | Hold | Action:u8 and hold session:u16. Starts or refreshes the requested hold for its current session. Repeat every 100 ms, with no refresh accepted beyond the hard travel cap |
| 11 | Stop | Empty. Cancels RS485 motion and clears the hold session for the addressed chair or group. A subsequent press must use a new session |
| 12 | Jog | Action:u8 and session:u16. Starts the chair's configured jog duration while refreshes for the same session continue |
| 13 | Timed travel | Action:u8, session:u16, duration in ms (u16), subject to local configured maximum and session refresh |
| 14 | Preset | Motor:u8 (1 or 2), session:u16. Starts a locally configured preset and requires session refresh throughout |
| 20 | Clear fault | Empty, unicast administrative operation. Uses the existing local fault-clear prerequisites |
| 21 | Restart | Empty, unicast administrative operation while idle. No group restart |

## RS485 and DMX command equivalents

| Action | WREN RS485 draft | DMX512 reservation |
| --- | --- | --- |
| Stop | Opcode 0x11 | Base channel 0 or arm channel 0 |
| Motor 1 Up | Hold 0x10, action 0x01 | Base channel 32 |
| Motor 1 Down | Hold 0x10, action 0x02 | Base channel 64 |
| Motor 2 Up | Hold 0x10, action 0x03 | Base channel 96 |
| Motor 2 Down | Hold 0x10, action 0x04 | Base channel 128 |
| Both motors Close | Hold 0x10, action 0x06 | Base channel 160 |
| Both motors Open | Hold 0x10, action 0x07 | Base channel 192 |
| Arm and refresh | Begin epoch plus a fresh, refreshed hold session | Arm channel 255 after a fresh transition from 0 |
| Jog, timed travel, presets | Opcodes 0x12, 0x13, 0x14 | Reserved for future design |
| Identity, telemetry, device name, group setting | Opcodes 0x01–0x06 | Use WREN RS485, Bluetooth or Home Assistant |

[DMX Control](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/DMX-Control.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
