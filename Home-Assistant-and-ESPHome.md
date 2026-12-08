# WREN C5 with Home Assistant and ESPHome

There are two ways to integrate a WREN C5 board. Use the complete WREN C5 Home firmware for a ready-to-use setup, or build your own firmware from the ESPHome YAML examples.

## WREN C5 Home firmware

New WREN C5 boards ship with WREN C5 Home installed. The board keeps its wired controls, supports direct Bluetooth control through the WREN C5 Home Android app, and connects to Home Assistant over Wi-Fi through the ESPHome integration.

1. Connect to the board in the Android app. In **Configuration**, open **Wi-Fi setup for Home Assistant** and connect the board to your network.
2. In Home Assistant, open **Settings → Devices & services**. Under **Discovered**, select **Add** on the WREN C5 card.
3. Open the WREN device page to find the motor controls, status and diagnostics.

If you need to install or recover the firmware over USB, choose the factory binary for your board revision. [WREN C5 Home quick start](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home) · [Firmware downloads and flashing guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board)

## ESPHome YAML for development

Use this route if you want to customise the ESPHome configuration or build and maintain your own firmware. Start with the example YAML, check that the configuration matches your board revision and wiring, and configure your network and API settings. Build and install it with ESPHome Device Builder, then add the resulting ESPHome device in Home Assistant.

The YAML examples are a starting point for a custom build. The controls and diagnostics depend on the configuration you compile. [WREN C5 ESPHome YAML examples](https://github.com/DitroniX/Home-Assistant-Dev/tree/main/YAML%20Examples/WREN%20C5)

### ESPHome integration example

The graphic below shows the WREN C5 ESPHome integration from the development examples.

![WREN C5 in ESPHome](https://github.com/DitroniX/Home-Assistant-Dev/blob/main/YAML%20Examples/WREN%20C5/wren-c5-esphome.png)

## Related wiki pages

[Home Assistant questions in the FAQ](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/FAQ#home-assistant-and-esphome)
