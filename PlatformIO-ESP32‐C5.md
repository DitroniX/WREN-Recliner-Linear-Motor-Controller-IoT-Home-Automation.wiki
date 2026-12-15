# PlatformIO for WREN C5

Use PlatformIO to build and upload development projects for the WREN ESP32-C5. To install or restore the released WREN C5 Home application, follow the USB flashing instructions for the factory binary. [WREN C5 Home firmware guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board)

[Open a project](#open-a-wren-example) · [Project configuration](#project-configuration) · [Build and upload](#build-upload-and-monitor) · [Troubleshooting](#troubleshooting)

## Open a WREN example

1. Install the **PlatformIO IDE** extension in Visual Studio Code.
2. Download or clone the WREN repository. Open the example folder that contains its own `platformio.ini`, such as **WREN ESP32-C5 Scan I2C Bus**.
3. Keep the example’s configuration and libraries together. PlatformIO installs the toolchain and dependencies on the first build.

[WREN PlatformIO examples](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/PlatformIO) · [PlatformIO IDE installation](https://docs.platformio.org/en/latest/integration/ide/vscode.html)

## Project configuration

The Basic and I2C scanner examples use the following ESP32-C5 settings. For an existing example, retain its `lib_deps` and any other project-specific options.

    [env:esp32c5]
    platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip
    board = esp32-c5-devkitc-1
    framework = arduino
    upload_speed = 921600
    monitor_speed = 115200

    ; Set these only if automatic port selection picks the wrong device.
    ; upload_port = COM10
    ; monitor_port = COM10

The upload rate controls flashing speed. The monitor rate must match the sketch’s serial output. Replace the example COM port with the one assigned to your board.

## Build, upload and monitor

1. For the first USB bench test, disconnect the motor loads. Connect a USB data cable to the board’s UART USB-C port.
2. In **PlatformIO → Project Tasks**, select the project environment and run **Build**. Check the output before running **Upload**, which replaces the application on the board.
3. Open **Monitor** to read the sketch output. If you started it after the board booted, reset the board to see the startup messages.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Unknown board ID | Confirm that the active environment uses the platform in the example and `esp32-c5-devkitc-1`. Older ESP32 platforms may lack this target. |
| Missing SConscript | Check that the selected environment uses the expected Arduino framework. If the package download was interrupted, close VS Code, move the affected package out of PlatformIO’s package directory, then reopen the project and build to reinstall it. |
| No serial port or port busy | Check the USB data cable and UART connector. Close any other serial monitor and set the port explicitly if auto-detection picks another device. |
| Upload stalls at Connecting | Check the COM port and try a lower upload speed such as 115200. If needed, hold **BOOT**, tap **RESET**, then release **BOOT** and retry. |
| Serial text is unreadable | Match `monitor_speed` to the baud rate configured in the sketch. |

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware) · [USB flashing and OTA updates](WREN-C5-Home-Firmware-Updates)

- [Arduino IDE](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Arduino-IDE.html)
- [COM Serial Port Monitor](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/COM-Serial-Port-Monitor.html)
- [WREN C5 GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html)
- [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
