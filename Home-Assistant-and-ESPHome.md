# WREN C5 with Home Assistant and ESPHome

For a walkthrough with the factory firmware, see [WREN C5 Home Assistant](WREN-C5-Home-Assistant). It shows automatic discovery, an example device page and the firmware update control.

There are two ways to integrate a WREN C5 board. Use the complete WREN C5 Home firmware for a ready-to-use setup, or build your own firmware from the ESPHome YAML examples.

## WREN C5 Home firmware

[Bluetooth setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Board Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

New WREN C5 boards ship with WREN C5 Home installed. The board keeps its wired controls, supports direct Bluetooth control through the WREN C5 Home Android app, and connects to Home Assistant over Wi-Fi through the ESPHome integration.

1. Connect to the board in the Android app. In **Configuration**, open **Board Wi-Fi setup** (called **Wi-Fi setup for Home Assistant** in earlier builds) and connect the board to your network.
2. In Home Assistant, open **Settings → Devices & services**. Under **Discovered**, select **Add** on the WREN C5 card.
3. Open the WREN device page to find the motor controls, status and diagnostics.

If you need to install or recover the firmware over USB, choose the factory binary for your board revision. [WREN C5 Home quick start](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Firmware downloads and flashing guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board)

## Firmware update options

WREN C5 Home supports over-the-air (OTA) updates from firmware **1.2612.2** on hardware **1.2611.105**. Once connected to Wi-Fi, the board checks automatically for releases for its hardware revision. Home Assistant shows **Up-to-date** when the installed firmware matches the available release.

| Your board | Update option |
| --- | --- |
| Running OTA-enabled WREN C5 Home firmware and connected to Home Assistant | Open **Settings → Devices & services → ESPHome**, then open your WREN device. Under **WREN C5 Home Firmware**, select **Update** when a release is available and the motors are stopped. Wait for the board to restart and reconnect, then check the reported firmware version. |
| Running firmware **1.2612.1**, blank, or needing USB recovery | Use the factory binary that matches the board hardware. For **1.2611.105**, the **1.2612.2** factory image enables future OTA updates. [Download the 1.2612.2 factory binary](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/raw/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board/WREN-C5-Home-fw-1.2612.2-hw-1.2611.105-factory.bin) · [USB flashing instructions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board#before-you-flash) |

[OTA firmware release history](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/OTA)

### Find the firmware update

On the WREN device page, scroll to **Configuration** and open **WREN C5 Home Firmware**. The board in this screenshot is already up to date.

![Home Assistant Configuration card with WREN C5 Home Firmware at the bottom](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-home-firmware-configuration.png)

When a newer release is available, the dialog shows the installed and latest versions. Select **Update** while the motors are stopped. This screenshot shows a private update offer on the spare board. The displayed versions are bench test versions.

![Home Assistant spare board screenshot showing Update available, both firmware versions and the Update button](https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/wren-home-firmware-update-available.png)


## ESPHome YAML for development

Use this route if you want to customise the ESPHome configuration or build and maintain your own firmware. Start with the example YAML, check that the configuration matches your board revision and wiring, and configure your network and API settings. Build and install it with ESPHome Device Builder, then add the resulting ESPHome device in Home Assistant.

The YAML examples are a starting point for a custom build. The controls and diagnostics depend on the configuration you compile. [WREN C5 ESPHome YAML examples](https://github.com/DitroniX/Home-Assistant-Dev/tree/main/YAML%20Examples/WREN%20C5)

### ESPHome integration example

The graphic below shows the WREN C5 ESPHome integration from the development examples.

![WREN C5 in ESPHome](https://github.com/DitroniX/Home-Assistant-Dev/blob/main/YAML%20Examples/WREN%20C5/wren-c5-esphome.png)

## Related wiki pages

[Firmware functions and safety](WREN-C5-Firmware)

[Home Assistant questions in the FAQ](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/FAQ.html#home-assistant-and-esphome)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
