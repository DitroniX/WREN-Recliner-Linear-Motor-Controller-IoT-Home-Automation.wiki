## WREN C5 GPIO Pin Matrix

## WREN ESP32-C5 GPIO

![WREN C5 Pin Matrix](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20C5%20Pin%20Matrix.png)

### I2C

 - SDA GP2
 - SCL GP3

### RS485

 - RXD GP0
 - TXD GP1
 - RX Enable GP23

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

 - Temperature Alarm GP7

### LEDs


 - LED GREEN GP27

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


### Logic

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


