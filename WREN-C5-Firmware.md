# WREN C5 Firmware

WREN C5 Home firmware runs on the ESP32-C5 controller board. It manages compatible low-voltage linear actuators, connects the board to local controls and reports its operating status.

[Firmware downloads and checksums](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board) · [WREN code examples](https://ditronix.github.io/code/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Code/) · [Firmware update guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

![Integration illustration showing the WREN C5 board, Android over Bluetooth LE, Home Assistant over Wi-Fi and ESPHome, and the shared RS485 or proposed DMX512 port](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-c5-home-integration-diagram.png)

[Android app and Bluetooth](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) · [RS485 Control](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html) · [DMX Control](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/DMX-Control.html)

## Firmware functions

| Function | What it does |
| --- | --- |
| Motor control | Processes requests from the original wired handset, the Android app or Home Assistant. Reports motion and board status. See [WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html). |
| Bluetooth Low Energy | Connects the Android app directly to the board for motor controls, configuration and diagnostics. The app can also provision the board's Wi-Fi connection. See [Bluetooth setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html). |
| Wi-Fi and Home Assistant | Connects the board to the local network for ESPHome controls and diagnostics, the read-only browser dashboard on supported firmware, and access to the firmware update feed. See [Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) and [Home Assistant integration](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html). |
| RS485 | Supported bench firmware lets you select the port mode, set a board address and see an ALIVE announcement. The coordinator commands and linked-chair movement described in the reference are provisional. See [RS485 Control](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html) and [RS485 Commands](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Commands.html). |
| Safety and fault reporting | The board has an independent hardware lockout circuit that can inhibit operation and signal the ESP32-C5. Firmware reports board status and faults through supported interfaces. See [Bench safety circuit testing](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Bench-Safety-Circuit-Testing.html). |
| Firmware updates | Supports USB installation from a factory image and, on OTA-enabled builds, updates over Wi-Fi. |

## Device IDs and names

- **Board ID.** The short ID is derived from the Bluetooth MAC address. For example, a Bluetooth address ending in C2:01:26 gives the board ID C20126. Use the ID or Bluetooth address to distinguish boards with similar names.
- **Device name.** Connect to the board in WREN C5 Home for Android. Open **Configuration**, enter a **Device name** such as Chair 1, then select **Update device name** and wait for **Name Saved**. Open **About** to check the device name, Bluetooth address, Wi-Fi IP and version information.
- **RS485 address.** This is a separate setting. Give each board on the same bus its own address. The bench firmware's ALIVE message reports the short board ID and saved address alongside the Bluetooth and Wi-Fi MAC addresses.

## DMX

DMX512 is a proposed mode for the same physical port used by RS485. The draft reserves two channels per chair, one for movement commands and one for arming. DMX remains greyed out in the current Android app. See the [DMX Control guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/DMX-Control.html) for the draft profile, channel values and RS485 comparison.

## Add the board to Home Assistant without YAML

1. Connect to WREN in the Android app over Bluetooth and open **Configuration → Board Wi-Fi setup**. Scan a Wi-Fi QR code or enter the network details.
2. Once the board has a Wi-Fi IP address, open **Settings → Devices & services** in Home Assistant. Find WREN under **Discovered** and select **Add** on its ESPHome card. If discovery does not find it, use **Add integration → ESPHome** and enter the board IP.
3. Open the device page to check the board name and see available motor controls, motion status and diagnostics such as supply voltage and board temperature.

The factory firmware already contains the ESPHome integration. Setup requires no YAML, compilation or reflashing. See the [Home Assistant and ESPHome guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html).

## View board status in a browser

On firmware with the read-only dashboard, connect the board to Wi-Fi and find its IP address under **About** in the Android app. From a browser on the same reachable network, open **http://BOARD-IP/** using that address. The page displays board status for diagnostics. Use the handset, Android app or Home Assistant for motion control.

## Button presses and functions

| Control | Behaviour |
| --- | --- |
| Wired handset or chair direction button | Hold for movement and release to stop. The original wired controls work without the app or Wi-Fi and take priority over app control. |
| Android movement button | Hold to move and release to stop. **Stop app movement** stops remote movement. |
| Onboard PROGRAM button | Use for USB bootloader entry when required by the flashing procedure. See the firmware folder for the board-specific sequence. |

## LED functions

| LED | Function |
| --- | --- |
| Blue status LED | Firmware-driven board status indicator on ESP32-C5 GPIO 27. |
| Amber test LED | Test indicator driven by the TCA6408A GPIO expander on P7. |

See the [GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html) and [GPIO expander guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/TCA6408A-GPIO-Expander.html) for signal assignments.

## Flash from a binary over USB

1. Check the hardware revision and select the matching **factory binary** in the [board firmware folder](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board). Record any settings you may need to restore and compare the file against the published SHA-256 checksum.
2. Stop the actuators and put the controller in a safe service state. Connect to the programming USB port with a data cable.
3. Follow the [USB flashing instructions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board#before-you-flash) to identify the serial port and write the factory image with Espressif esptool. The factory image installs the bootloader, partition layout and application.
4. Restart the board, confirm the firmware version and check the configuration before returning it to service.

Use the factory image for initial installation or USB recovery. The app-only OTA binary is for the board's update service.

## How OTA works

1. With the board connected to Wi-Fi and the internet, OTA-enabled firmware checks an HTTPS release manifest for its hardware revision. The manifest identifies the offered version and its application image.
2. Start the installation from the **WREN C5 Home Firmware** update entity in Home Assistant. A compatible Android app and board build can also start it over Bluetooth. In either case the board downloads the image itself over Wi-Fi.
3. Keep the actuators stopped and the board powered and connected until it restarts. After it reconnects, confirm the installed version. OTA-enabled releases use a rollback-capable bootloader. If the installed firmware predates OTA or USB recovery is needed, follow the factory flashing instructions.

[OTA steps and screenshots](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html) · [OTA releases and manifests](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/OTA)
