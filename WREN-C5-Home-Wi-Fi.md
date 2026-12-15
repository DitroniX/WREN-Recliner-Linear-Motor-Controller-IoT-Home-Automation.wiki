# WREN C5 Home – Wi-Fi

[WREN C5 Home](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

## Connect the board to Wi-Fi

1. Connect to your board in the Android app over Bluetooth.
2. Open **Configuration → Board Wi-Fi setup**. Some earlier app versions call this **Wi-Fi setup for Home Assistant**.
3. Scan a Wi-Fi QR code or enter your network name and password. The password is hidden by default in builds with the eye toggle.
4. When the board joins, check its network name and IP address in the setup panel. The main screen shows the board’s Wi-Fi and Home Assistant status separately.

## Turn board Wi-Fi off or back on

> **Bench preview.** The checkbox and reconnect screens below were verified on a spare board with test firmware and a test Android build. Check the release notes for public availability.

Untick **Board Wi-Fi enabled** to take the board offline. It keeps the saved network and remembers the setting through a reboot. Bluetooth and wired controls remain available. Home Assistant and over-the-air firmware updates need the board back on Wi-Fi.

Tick the box again to rejoin the saved network. **Connecting to Wi-Fi…** appears until the board reports an IP address. **Close** stays in the same place.

| Wi-Fi off | Connecting | Wi-Fi connected |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-wifi-off.png" width="290" alt="Wi-Fi off with Bluetooth still available"> | <img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-wifi-connecting.png" width="290" alt="Board joining its saved network"> | <img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-wifi-on.png" width="290" alt="Wi-Fi connected with the network name and IP address greyed out"> |

[WREN C5 Home](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Firmware functions and safety](WREN-C5-Firmware) · [Home Assistant setup](WREN-C5-Home-Assistant)
