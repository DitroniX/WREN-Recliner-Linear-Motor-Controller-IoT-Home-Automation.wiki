# WREN C5 Home

[WREN C5 beginner’s guide](WREN-C5-Beginners-Guide) · [Compare the Android apps](WREN-C5-Android-Apps)

[WREN C5 Firmware](WREN-C5-Firmware) · Functions, USB flashing and OTA updates.

WREN C5 is a compact controller board for compatible low-voltage linear actuators. New boards ship with WREN C5 Home firmware installed. Use the original wired controls, the WREN C5 Home Android app over Bluetooth, or Home Assistant over Wi-Fi.

## Home Assistant integration

Once connected to Wi-Fi, WREN C5 Home appears under **Discovered** in Home Assistant. Add it as an **ESPHome device** to get local motor controls, motion status and board diagnostics. You can use a Home Assistant dashboard in a web browser or the Home Assistant app on Android, iPhone or iPad. [Home Assistant and ESPHome setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

## Board, cable and enclosure

For a compatible recliner, the WREN C5 board fits into the existing control wiring using a cable with a **5-pin DIN plug and socket**. The cable has **six conductors** for the installation: DC positive, DC negative, and four control signals. The board can be fitted in an optional enclosure with cable glands. The complete kit includes the board, cable and enclosure. [Recliner connector and fitting guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Electric-Recliner-Chair-Connector.html)

[WREN C5 board](https://ditronix.net/products/wren-esp32-c5-recliner-linear-motor-controller-iot-home-automation-rs485-dmx) · [5-pin DIN cable](https://ditronix.net/products/wren-cable-din-5-pin-power-recliner-chair-six-wires) · [Optional enclosure](https://ditronix.net/products/enclosure-abs-ip65-bmc-70020-with-glands) · [Complete WREN C5 kit](https://ditronix.net/products/wren-kit-esp32-c5-recliner-linear-motor-controller-iot-home-automation-rs485-dmx)

![WREN C5 Home overview showing the board, Android controls and example applications](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Code/WREN%20C5%20Home/Images/WREN%20C5%20Home.png)

## Quick start

[Bluetooth setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Board Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

1. **Board firmware.** Power up your board. If you need to flash hardware **1.2611.105** over USB, use the **[WREN C5 Home 1.2612.4 factory binary](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/raw/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board/WREN-C5-Home-fw-1.2612.4-hw-1.2611.105-factory.bin)**, released **8 December 2026**. [USB flashing instructions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board#before-you-flash)
2. **Android.** [Try WREN C5 Home for Android](#android-early-access). After installation, open the app, select your board and connect over Bluetooth.
3. **Home Assistant.** In the Android app, open **Configuration → Board Wi-Fi setup** (called **Wi-Fi setup for Home Assistant** in earlier builds). Scan a Wi-Fi QR code or enter the network details. Once the board is online, open **Settings → Devices & services** in Home Assistant and select **Add** on the WREN card under **Discovered**. The board checks for firmware updates automatically. To install an available release, open the WREN device and select **Update** under **WREN C5 Home Firmware** while the motors are stopped.

[Home Assistant OTA and USB update options](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html#firmware-update-options) · [View the Home Assistant update screenshot](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-home-firmware-update-available.png) · [OTA firmware release history](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/OTA)

**Android early access update.** Version **1.2612.4 (build 63)** was submitted on 8 December 2026. In About, the bordered device panel shows live supply voltage and board temperature below the device name. The in-app Privacy policy dialog links to the dedicated notice. [Release status](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation#updates) · [DitroniX App Privacy](https://ditronix.net/pages/app-privacy)

<a id="android-tester-qr-code"></a>

### Android early access

WREN C5 Home is free to download and test, with no in-app advertising. You can explore the app without a WREN C5 board.

[Android tester invitation and artwork](WREN-C5-Home-Android-Early-Access)

Anyone is welcome to request early access. Google Play calls this release a closed test because it uses a tester list. [Request access](https://ditronix.net/pages/contact) with the email address you use for Google Play. Once it is added, [opt in to the test](https://play.google.com/apps/testing/net.ditronix.wrenc5home) and [install WREN C5 Home](https://play.google.com/store/apps/details?id=net.ditronix.wrenc5home) with the same account.

Already on the tester list? Scan the QR code to opt in.

<a href="https://play.google.com/apps/testing/net.ditronix.wrenc5home"><img src="https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Code/WREN%20C5%20Home/Images/WREN%20C5%20Home%20Android%20tester%20QR.png" width="180" alt="Scan to opt in to WREN C5 Home Android early access"></a>

## Further information

- [WREN C5 Home downloads and operating information](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home)
- [BLE Demo and Home feature comparison](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code#ble-demo-and-home-feature-comparison)
- [RS485 control and wiring](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html)
- [ESPHome development examples](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)
- [DMX control proposal](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/DMX-Control.html)

## Related wiki pages

[WREN Wiki home](Home) · [Home Assistant setup](WREN-C5-Home-Assistant)

[Frequently asked questions](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/FAQ.html) · [Electric recliner chair connector](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Electric-Recliner-Chair-Connector.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
