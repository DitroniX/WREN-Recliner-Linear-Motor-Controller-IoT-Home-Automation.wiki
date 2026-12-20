## WREN C5 GPIO Pin Matrix

## WREN ESP32-C5 GPIO

The assignments below are for WREN C5 hardware revision **1.2611.105**. RS485 TX and RX are named from the ESP32-C5 side. [I2C bus](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/I2C.html) · [RS485 control](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html)

![WREN C5 Pin Matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20C5%20Pin%20Matrix.png)

### I2C

 - SDA GP2
 - SCL GP3

### RS485

 - UART1 TXD: GPIO 0
 - UART1 RXD: GPIO 1
 - RS485 transmit enable: GPIO 23 (active high)

### ADC

 - ADC/DCV GP4

### Linear Motor Drivers - External Button Sense Inputs

 - IN_1A GP8 
 - IN_1B GP9 
 - IN_2A GP14 
 - IN_2B GP13

### Linear Motor Drivers - Watchdog and Safety

 - EN1 GP5 
 - EN2 GP6 
 - SFLAG GP10

### GPIO

 - Temperature alarm: GPIO 7
 - PROGRAM button: GPIO 28 (active low)

### LEDs


 - Status LED: GPIO 27 (called the blue LED in WREN C5 Home firmware)

## TCA6408A GPIO Expander

![TCA6408A GPIO Expander Pin Matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20C5%20TCA6408A%20Pin%20Matrix.png)

### Linear Motor Drivers - Outputs

 - EN_1 P0 
 - OUT_1A P1 
 - OUT_1B P2 
 - EN_2 P3 
 - OUT_2A P4 
 - OUT_2B P5 


 - User Test Point P6 
 - LED Amber (Test) P7


### Expander output patterns

These examples show raw board signal patterns. WREN C5 Home maps extend and retract in firmware, and the app can reverse motor direction. [TCA6408A pin functions](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/TCA6408A-GPIO-Expander.html)

	// Motor 1
	EN1      -> output |= (1 << 0);
	OPEN1    -> output |= (1 << 1);
	CLOSE1   -> output |= (1 << 2);

	// Motor 2
	EN2      -> output |= (1 << 3);
	OPEN2    -> output |= (1 << 4);
	CLOSE2   -> output |= (1 << 5);

Output Byte

Meaning

	`0x03` EN1 + OPEN1
	`0x05` EN1 + CLOSE1 
	
	`0x18` EN2 + OPEN2
	`0x28` EN2 + CLOSE2 
	
	`0x1B` Both motors OPEN 
	`0x2D`  Both motors CLOSE 

## Related guides

[WREN C5 Home setup](WREN-C5-Home) · [Firmware functions and safety](WREN-C5-Firmware) · [Board schematics](Schematic-Diagrams) · [Bench safety and lockout](Bench-Safety-Circuit-Testing)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
