The TCA6408A GPiO Expander is used to provide additional GPIO Outputs

This is on the I2C bus:

* 0x21 | TCA6408A GPIO Expander

## Platform IO and Arduino

Platform IO and Arduino code may use this excellent library from Rob Tillaart

[https://github.com/RobTillaart/TCA6408A_RT)](https://github.com/RobTillaart/TCA6408A_RT)

Code examples may be found in the WREN Code folder:

[https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code)

## Home Assistant (Work in Progress)

The code for Home Assistant (ESPHome), may be found here:

[https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code)

Note: As ESPHome does not currently support the TCA6408A natively, an external component is being created - current in development.


