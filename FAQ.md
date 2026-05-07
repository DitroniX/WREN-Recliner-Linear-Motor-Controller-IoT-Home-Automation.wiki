# Welcome to the **WREN** FAQ

![WREN Board](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20-%20Board.png)

## Are the chair, or remote wired handset, buttons captured and still used?

Yes, all existing buttons are captured and used in exactly the same way as they are now.

The buttons on the chair, or remote wired handset, are fed into the **WREN** board and will work in the same way as they do now but with additional functionality.

An example is to double tap and force the chair into an upright position, or even to fully extend, ready for your home cinema experience.

## Can you add multiple pressing of buttons, to add additional functionality?

Yes, you can treat the chair buttons, as if they are just 'tactile buttons' on inputs to an MCU. 

This means you could detect singe, double etc. pressing of buttons and the **WREN** firmware can detect these and add functionality as needed.

## Can the **WREN** work on an electric bed?

Yes, any equipment that has a linear motor, or two, can use the **WREN** board.

As the board operates from up to 48V, it allows a wide range of uses.

## Will the **WREN** board work with Home Assistant?

Yes, you can control the **WREN** from ESPHome.

## Can the **WREN** accept both buttons and MQTT control of the chair?

Yes, as the buttons are treated like normal inputs, you can control the chair, bed etc., from either physical buttons, or software, such as MQTT, ESPHome etc.

## Does **WREN** provide smooth motor control?

Yes, **WREN** linear motor control electronics for safety and quality control, as opposed to using a low cost relay control.

This means the **WREN** safely senses the linear motor movement for over-loading, over-current, over-temperature etc.

## Can I control **WREN** via DMX?

Yes, as DMX and DMX512 uses the industry standard RS485, you can now directly control **WREN**.

The new **WREN** has a standard RS485 interface on the board.

You can equally 'parallel' all the **WREN** RS485 interfaces and still individually, or group, all the **WREN** boards, via RS485 or DMX.

## Where do I put the **WREN**?

As the **WREN** board itself is small, and is design to fit inside an enclosure, the **WREN** is safely tucked away under the chair.

## I have a Home Cinema, can I use a **WREN** top control ALL chairs?

Yes, your Home Cinema automation could easily control all chairs, singly or all at the same time.

## Can I program the **WREN** board in Arduino IDE?

Yes, the **WREN** board can be thought of as an ESP32-C5 SDK developer board, so you can use any development platforms like Arduino IDE, Platform IO, ESPHome, Espressif IoT Development Framework (ESP-IDF) etc.

## When developing code for the **WREN**, can the board run from USB 5V?

Yes, the board can run from USB 5V, and/or, the DC from the chair.   

You can safely have both connected, as the supplies are isolated via diodes on board.

## Does **WREN** require a Power Supply?

No additional power supply is required. **WREN** takes it’s DC power from the existing recliner 24V, or 29V, DC Power Supply, through the DIN connector.

## Can my chair buttons, be used to control all chairs simultaneously?

Yes, as the buttons and motor control are separated within **WREN**, you could create this functionality using Home Automation, or even using the RS485 interface control between attached **WREN** boards.

## Can I operated chairs from my phone?

Yes, using Home Automation, or even the built-in **WREN** ESP32-C5 Bluetooth, you could control the **WREN**.  Custom Arduino or ESPHome firmware will be required.

## My recliner uses side of chair buttons, which has a USB charging socket built in. Will these still work?

Yes, both the existing chair buttons, and USB charging socket, will still work when **WREN** is plugged in.

## Will **WREN** work with any recliner?

**WREN** has been successfully tested on a large number of recliners, based on the standard (OKIN type), 5 pin DIN connector. 

For this reason, **WREN** controller should work on all 24V/29V one, and two, motor recliners.

## Do I need to unplug the **WREN** at night to save power?

The **WREN** is designed to be safely left plugged in, so no, you do not need to unplug. 

**WREN** is a very low power device, much the same as other Home Automation devices like Google Home or Alexa.

## Will fitting a **WREN** invalidate my chair warranty?

Fitting a **WREN** is simply unplugging an existing in-line DIN connector and placing the **WREN** in line. For this reason, no modifications, are made to your recliner. 

Much like if you unplugged the side of chair controls and plugged in a hand controller. 

No damage can be caused to the chair motors through using a **WREN**.

## Can I control all my home cinema recliners at the same time from a single **WREN**?

**WREN** has been designed to control a single reclining chair. However, multiple **WREN**’s (aka a Flock), could be setup to be custom controlled ‘group’ from a single command, scenario, or theme.

e.g. You could maybe setup a command within your home automation system, something like ‘film starting’ and all chairs recline, or ‘film finished’ and all chairs go to the upright position. Unsure about the ice cream interval scenario ;).

## Is **WREN** safe to leave connected?

**WREN** incorporates electrical, and thermal, safety devices which shutdown, or disables, the controller upon an issue such as a motor fault, or unusual temperature increase.

## Where are the **WREN** products made?

The **WREN** is Designed and Made in Great Britain.

## Can I make my Electric Recliner go upright if the door bell rings?

Yes, you could in theory do this quite easily. 

You may require a home automation, smart door bell. Then setup a scenario, or automation, within your home automation to send an upright command to **WREN**.

Home Assistant can be used for this.

## I want to control a 12V DC Linear Motor, will **WREN** work with this?

**WREN** has been designed to work from 12V to 48V DC. Whatever the input voltage, the motor drive output voltage will follow. 

For this reason, you can safely use **WREN** to control your 12V Linear Motor. Do though check the maximum current requirements for your motor, as **WREN** is limited (for safety reasons), to 2.8A per motor.

## Can I have different input voltage control, to the motor output voltage?

**WREN** has been design to completely and safely isolate the input and output. 

For this reason, you could for example, run **WREN** from a standard 24V, or 29V, DC supply reclining chair and provide a controller voltage to the input, anywhere from 12V to 48V.

## My mains voltage is different to Europe, will **WREN** still work?

For safety reasons, reclining chairs operate on DC power, via an AC mains power supply often strapped under the chair base. 

For this reason, **WREN** will work anywhere in the World.

## Could I manually control multiple **WREN**s from a single hand controller?

As the **WREN** controller completely isolates the input and output, you could easily electrically parallel the inputs (excluding the power pin), and safely control any number of **WREN**'s from a single hand controller.

## My Heated Massage Recliner has a 8 pin connector, will **WREN** work?

**WREN** has been designed for the standard 5 pin DIN connection. 

It is possible though, with a custom adaptor cable, **WREN** could still work with your chair. However, as we are not familiar with your chair details, we cannot unfortunately assist without further information. 

Please feel free to provide information to us.

## Will my reclining chair hand controller still work with **WREN**?

Yes, your hand controller will still work. 

You would simply plug **WREN** inline with the reclining chair hand controller connector.

## I have a very old mains powered electric reclining chair, will **WREN** work with this?

For safety reasons, reclining chairs operate on DC power, via power supply often strapped under the chair base. 

For this reason, whilst your electric reclining chair is mains powered, the actual motor(s), and controls, all operate on low voltage, often 24V or 29V DC. For this reason, it is quite probable that **WREN** will work with your recliner. 

You will need to research under the chair and find the 5 pin DIN connector (often cable tied).

## I am a developer. Is it safe for me to use the **WREN** SDK, without a case?

**WREN** only operates on low voltages, typically 24V or 29V DC. 

No high voltages, or mains, will ever be present on **WREN**, so yes, it would be safe to use the **WREN** without a case. 

Please be mindful though, that you do not short any parts of the SDK PCB, as this may damage the board and it will obviously not be covered under warranty in such cases.
