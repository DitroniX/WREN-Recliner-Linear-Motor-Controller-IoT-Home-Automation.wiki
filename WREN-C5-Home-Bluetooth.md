# WREN C5 Home – Bluetooth

[Compare the WREN C5 Android apps](WREN-C5-Android-Apps)

## Board status, safety and Home Assistant

- Match the short board ID when several boards have similar names. In **About**, check the board name, Bluetooth address, firmware version and Wi-Fi IP.
- The blue LED shows one short flash per second without a Bluetooth client and two short flashes per second when connected. Two longer flashes indicate a successful Wi-Fi join on firmware that supports that indication. [Board buttons, LED meanings and fault acknowledgement](WREN-C5-Firmware)
- After a fault, stop motion and correct the cause before acknowledging it. The physical button is **PROGRAM (PGM / S1)**. Firmware clears its latch only when the safety signal has cleared and the board is stopped. [Safety and interlock details](WREN-C5-Firmware#what-clears-the-safety-interlock)
- Use **Configuration → Board Wi-Fi setup** to connect the board for its read-only browser dashboard, Home Assistant discovery and OTA updates. [Home Assistant device setup](WREN-C5-Home-Assistant) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

[WREN C5 Home](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

## Connect to your board

1. Turn on Bluetooth on your Android phone or tablet. Allow Nearby devices access when prompted.
2. Open **WREN C5 Home** and tap **Search**.
3. Select your board by the name and identifier shown in the list. Complete the Android pairing prompt if one appears.
4. Check that the Bluetooth indicator says **Connected** and that the displayed board name matches the device you wanted.

| Find your board | Confirm the connection |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-bluetooth-discovery-cropped.png" width="325" alt="Find your WREN C5 dialog listing Chair 1 and Chair 2"> | <img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-bluetooth-connected-cropped.png" width="325" alt="WREN C5 Home connected to Chair 1"> |

## Reconnect to a board

Under **Configuration**, enable **Auto-connect on open** to reconnect to the remembered board when the app opens. To switch boards, tap **Disconnect**, then **Search** and select the other board.

<img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/board-bluetooth-configuration-cropped.png" width="325" alt="Configuration with Auto-connect on open checked">

If the board is missing from search, check that it has power and is nearby. If another app is connected to that board, disconnect it and try again.

## Board settings and control

Use **Configuration** to name the selected board or open **Board Wi-Fi setup**. Direct Bluetooth control and the original wired handset work with board Wi-Fi off. The Wi-Fi and Home Assistant indicators report the selected board’s status.

[WREN C5 Home](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
