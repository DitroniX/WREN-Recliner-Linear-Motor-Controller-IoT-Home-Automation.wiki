# WREN C5 Home

WREN C5 Home comes preinstalled on new WREN C5 boards. 

Use the original wired controls, connect directly over Bluetooth LE from Android, or control the board over Wi-Fi through Home Assistant.

## Quick start

1. **Board firmware.** Power up the board. For recovery or a manual update, match the hardware revision to the [firmware download and flashing guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board).
2. **Android.** [Join the Google Play closed test](https://play.google.com/apps/testing/net.ditronix.wrenc5home), then [install WREN C5 Home](https://play.google.com/store/apps/details?id=net.ditronix.wrenc5home). Open the app, select your board and connect over Bluetooth.
3. **Home Assistant.** In the Android app, open **Configuration → Wi-Fi setup for Home Assistant**. Scan a Wi-Fi QR code or enter the network details. Once the board is online, open **Settings → Devices & services** in Home Assistant and select **Add** on the WREN card under **Discovered**. 

The ESPHome integration exposes the board as a device with motor controls, status and diagnostics. [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/)

After setup, use the Home Assistant dashboard in a browser or the Home Assistant app on Android, iPhone or iPad.

## Further information

- [WREN C5 Home downloads and operating information](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home)
- [BLE Demo and Home feature comparison](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code#ble-demo-and-home-feature-comparison)
- [RS485 control and wiring](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/RS485-Control)
- [ESPHome development examples](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Home-Assistant-and-ESPHome)
- [DMX control proposal](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/DMX-Control)

## Related wiki pages

[Frequently asked questions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/FAQ) · [Electric recliner chair connector](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Electric-Recliner-Chair-Connector)
