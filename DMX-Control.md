# DMX Control

[Jump to the DMX channel and command table](#proposed-two-channel-profile) · [RS485 and DMX command equivalents](#rs485-and-dmx-command-equivalents)

> **Provisional profile.** DMX is reserved for development. The Google Play app shows DMX greyed out in Configuration.

The WREN C5 has one physical RS485 interface. The proposed DMX mode uses that interface as a DMX512 receiver at **250,000 baud, 8N2**. A board uses one port mode at a time.

The proposed DMX profile is intended for WREN C5 Home firmware. See the [WREN C5 Home firmware folder](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board) for published binaries, release notes and flashing instructions.

## Proposed two-channel profile

The base channel selects the action. The following channel is reserved for arming. The proposal requires a fresh arm after Stop, loss of signal or local takeover. The receive-only profile provides no acknowledgement or telemetry.

| Slot | Raw value | Proposed WREN action |
|---|---|---|
| Base | 0 | Stop |
| Base | 32 | Motor 1 Up |
| Base | 64 | Motor 1 Down |
| Base | 96 | Motor 2 Up |
| Base | 128 | Motor 2 Down |
| Base | 160 | Both motors Close |
| Base | 192 | Both motors Open |
| Base + 1 | 0 | Disarm |
| Base + 1 | 255 | Arm after a fresh transition from Disarm |
| Either | Other values | Stop and disarm |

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

[RS485 Control and app setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html) · [DMX512-A specification](https://tsp.esta.org/tsp/documents/docs/ANSI%20E1.11%20-%202024.pdf)

## Related wiki pages

[Firmware functions and safety](WREN-C5-Firmware) · [RS485 command reference](RS485-Commands)

[WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
