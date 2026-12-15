The **WREN** board under goes a range of software and hardware safety testing.

Independent of the ESP32-C5, the WREN board has an electronic hardware safety circuit which monitors a range of sensors and if tripped, will lock out the board.  These include:

 - Low Voltage Electrical Safety
 - Overload Electronic Hardware Lockout
 - Thermal Overload
 - Voltage Overload
 - Current Overload
 
Physical testing is completed on a range of test beds and environments, to ensure the boards safe operation.

The Electronic Hardware Lockout operates independently of the MCU.  It does though provide an alert signal to the MCU.

Example of some bench testing of the original WREN 12S:

![Example of some WREN Bench testing](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%2012S%20SDK%20%20Production%20Electrical%20Testing.jpg)


### WREN Test Jig example with Controller

![WREN Test Jig with Controller](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20Test%20Jig%20with%20Controller.jpg)

## Related wiki pages

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware) · [Serial monitoring](COM-Serial-Port-Monitor)

[GPIO pin matrix](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/GPIO-Pin-Matrix.html) · [TCA6408A GPIO expander](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/TCA6408A-GPIO-Expander.html) · [Schematic diagrams](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Schematic-Diagrams.html)
