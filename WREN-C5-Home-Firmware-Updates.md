# WREN C5 Home firmware updates

[WREN C5 Home](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

> **Android preview.** The phone update sequence below was captured on a spare board with a private test build. Check the Android listing before relying on it in the Play version.

An update to **board firmware** changes the software running on the WREN C5 board. An update to the **Android app** changes the software on your phone. Google Play handles Android app updates separately.

[Update from Home Assistant](#update-from-home-assistant) · [Update from the Android app](#update-from-the-android-app) · [Update without Home Assistant](#update-without-home-assistant) · [Install over USB](#install-over-usb)

## Update from Home Assistant

1. Connect WREN C5 Home to Wi-Fi and add it to Home Assistant through ESPHome.
2. Open the board's device page and select **WREN C5 Home Firmware**.
3. Review the offered version and select **Update**. The board checks for updates automatically and waits for you to start the installation.
4. Keep the board powered, connected to Wi-Fi and stopped. After it restarts, wait for the device to come back online and check the installed version.

[Home Assistant and ESPHome guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

## Update from the Android app

Use a WREN C5 Home Android build and board firmware that support phone-initiated updates. Connect to the board over Bluetooth, then open **Configuration → Board Wi-Fi setup** to join a network with internet access. If you enter Wi-Fi details manually, the password is hidden by default. Tap the eye to check it, then tap again to hide it. Home Assistant is optional. The board checks the update feed over Wi-Fi. When you select **Update**, the phone sends the request over Bluetooth and the board downloads the firmware itself.

| Stage | What you see |
| --- | --- |
| **Update available** | Select the blue **Board update available** banner. |
| **Confirm** | Check the installed and available versions. Keep the board powered and stopped, then select **Update**. |
| **Installing** | The connection button is disabled and reads **Updating board…**. |
| **Reconnecting** | The board restarts. The disabled connection button reads **Reconnecting…** while the app restores the existing Bluetooth connection. |
| **Verified** | Once the app reads the expected firmware version, it shows a success message and restores **Disconnect**. You can also check the version under **About**. |

![Five stages of a WREN C5 Home firmware update on Android](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/android-ota-timeline.png)
### Update without Home Assistant

With a compatible Android app and board firmware, you can start an update from your phone even when Home Assistant is offline or absent. The phone sends the request over Bluetooth, and the board downloads the update over Wi-Fi. Leave the board connected to a Wi-Fi network with internet access until the update finishes.

The screenshot shows this bench test in progress with Home Assistant disconnected.

![The Android app shows firmware installation in progress with Home Assistant disconnected](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/android-ota-install-no-home-assistant.png)

If the app cannot verify the new version, the connection button becomes available again after a timeout. Reconnect and check **About** before retrying.

[Board Wi-Fi setup and screenshots](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html)

## Install over USB

Use the **factory image** for your board's hardware revision when installing from USB. The OTA image is used by the board's update service.

[Board firmware and USB flashing instructions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board) · [OTA release history](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/OTA)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Firmware functions and safety](WREN-C5-Firmware) · [Home Assistant setup](WREN-C5-Home-Assistant) · [Serial monitoring](COM-Serial-Port-Monitor)
