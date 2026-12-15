# Linear Motors

A screw-driven linear actuator converts a motor’s rotation into straight-line movement. The actuator extends or retracts to move a mechanism such as a recliner backrest, a hinged greenhouse vent or a tilting solar-panel frame.

WREN C5 can drive compatible low-voltage DC actuators. Before choosing an actuator, check its voltage and current requirements, stroke, force, mounting geometry and end-of-travel limits. The right actuator and mounting arrangement depend on the application.

![Linear Motors and Actuators](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/Linear%20Motors%20and%20Actuators.png)

## Examples of linear motor use

### Recliner backrest and footrest

A recliner uses linear movement to change the angle of its backrest or raise and lower its footrest. Some chairs use a separate actuator for each movement. [See the recliner kit and connections](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Linear-Motor-Kit.html).

### Greenhouse roof vent

An actuator can push a hinged vent open and pull it closed. Choose mounting points and a stroke that allow the vent to reach both positions without binding. With a temperature sensor and WREN C5 Home integrated into Home Assistant, the vent can also respond to greenhouse temperature.

![A WREN C5 and linear actuator open a greenhouse roof vent, with automatic, phone and voice control](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-greenhouse-ventilation-rounded.svg)

### Solar-panel tilt

An actuator can adjust the angle of a hinged panel frame. The illustration shows a two-actuator concept. The frame, hinges and actuator mounts need to suit the load and wind exposure. A two-actuator design also needs a way to keep both sides moving together so the frame does not twist.

![WREN C5 solar-panel tilting concept with two linear actuators lifting a rigid frame about fixed front hinges](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-solar-panel-tilting-rounded.svg)

[WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html) · [Home Assistant and ESPHome](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Bench safety and lockout](Bench-Safety-Circuit-Testing) · [Firmware functions and safety](WREN-C5-Firmware)
