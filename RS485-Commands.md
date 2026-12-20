# RS485 Commands

This reference covers the proposed WREN C5 coordinator protocol and the draft DMX512 equivalents. For addressing, wiring and app setup, see [RS485 Control](RS485-Control).

[Jump to the RS485 command table](#provisional-wren-rs485-commands) · [Jump to the DMX equivalents](#rs485-and-dmx-command-equivalents)

RS485 port selection and the ALIVE announcement are integrated into WREN C5 Home bench firmware. The setup guide shows ALIVE output from build 1.2612.39. The coordinator opcodes below remain provisional. See the [WREN C5 Home firmware folder](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board) for published binaries, release notes and flashing instructions.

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

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
