# Arduino IDE for WREN C5

Use Arduino IDE to build and upload development sketches for the WREN ESP32-C5. 

If you want to install or restore the released WREN C5 Home firmware, use the factory binary and USB flashing procedure. 

[WREN C5 Home firmware guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board)

[Install board support](#install-esp32-board-support) · [Connect and select the board](#connect-and-select-the-board) · [Verify and upload](#verify-and-upload-a-sketch) · [Troubleshooting](#troubleshooting)

## Install ESP32 board support

1. Open **Preferences** in Arduino IDE and add Espressif’s stable package URL to **Additional Boards Manager URLs**.
2. Open **Boards Manager**, search for **esp32**, and install **esp32 by Espressif Systems**. Choose a version with ESP32-C5 support.
3. Restart Arduino IDE if the new board choices do not appear.

Package URL: <https://espressif.github.io/arduino-esp32/package_esp32_index.json>

[Espressif Arduino-ESP32 installation instructions](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)

## Connect and select the board

For a first USB bench test, disconnect the motor loads. Use a USB data cable and connect to the WREN C5’s USB-C UART port.

1. Under **Tools → Board**, choose **ESP32C5 Dev Module** or the equivalent ESP32-C5 development profile supplied by the installed package.
2. Under **Tools → Port**, choose the serial port that appears when the board is plugged in. On Windows it appears as a COM port.

![ESP32-C5 board selection in Arduino IDE](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/Arduino%20ESP32C5%20Dev%20Selection.png)

![Board and serial port picker in Arduino IDE](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/Arduino%20IDE%20ESP32-C5%20Board%20and%20Port.png)

## Verify and upload a sketch

1. Open a sketch from the Arduino examples folder. Follow the example’s library and configuration notes.
2. Click **Verify** to compile, then **Upload** to flash the board. Uploading a sketch replaces the application currently running on the board.
3. Open **Serial Monitor** and match the baud rate to the sketch’s serial configuration. If startup output has already passed, reset the board with the monitor open.

[WREN C5 Arduino examples](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/Arduino)

## Troubleshooting

| Symptom | Check |
| --- | --- |
| ESP32-C5 is missing from the board menu | Check that the Espressif package is installed and supports ESP32-C5. |
| No serial port appears | Use a known USB data cable and the board’s UART USB-C port. Unplug and reconnect to identify which port appears. |
| The port is busy | Close other serial monitors or terminal programs using it. |
| Upload stalls at Connecting | Check the selected port. If the board uses BOOT and RESET buttons, hold **BOOT**, tap **RESET**, then release **BOOT** and retry. |
| Serial text is unreadable | Match the monitor baud rate to the sketch. |

[Arduino upload troubleshooting](https://support.arduino.cc/hc/en-us/articles/4403365313810-If-your-sketch-doesn-t-upload)

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware) · [USB flashing and OTA updates](WREN-C5-Home-Firmware-Updates)

- [PlatformIO for ESP32-C5](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/PlatformIO-ESP32%E2%80%90C5.html)
- [COM Serial Port Monitor](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/COM-Serial-Port-Monitor.html)
- [WREN C5 GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html)
- [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
