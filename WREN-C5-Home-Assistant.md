# WREN C5 Home Assistant

The factory WREN C5 Home firmware has ESPHome built in. Once the board joins your network, Home Assistant can discover it and add its controls and diagnostics. Setup requires no YAML or custom firmware.

## Add the board

1. Connect to the intended WREN board in the Android app over Bluetooth. If several boards have similar names, match the short board ID in the app.
2. Open **Configuration → Board Wi-Fi setup**. Scan a Wi-Fi QR code or enter the network details. Wait for the board to show its IP address.
3. In Home Assistant, open **Settings → Devices & services**. Under **Discovered**, select **Add** on the WREN ESPHome card.
4. If the board does not appear, check that Home Assistant can reach the board on the network. Use **Add integration → ESPHome** and enter the board IP shown in the Android app.

[Android Bluetooth setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Board Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html)

## Example device page

Open **Settings → Devices & services → ESPHome** and select the WREN device. The device page groups its motor controls, motion and fault status, and diagnostics such as supply voltage and board temperature. Available entities depend on the installed firmware. The Configuration card below shows where to find the firmware update entity.

![Example WREN C5 device page in Home Assistant showing its Configuration card and the firmware update entity](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-home-firmware-configuration.png)

Use the Android app's **About** screen to check the board name and IP if you need to identify it. The original wired handset remains available for local control.

## Update the board firmware

For a board already running OTA-enabled firmware, open **WREN C5 Home Firmware** on its Home Assistant device page. If a release is offered, stop the actuators, select **Update**, and keep the board powered and connected to Wi-Fi. After it restarts and reconnects, verify the installed version. The board downloads the update over Wi-Fi.

[Complete firmware update guide and USB recovery](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html#update-from-home-assistant) · [WREN firmware functions and downloads](WREN-C5-Firmware)

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [ESPHome integration and development](Home-Assistant-and-ESPHome)
