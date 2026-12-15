# Welcome to the **WREN** FAQ

[Bluetooth setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Bluetooth.html) · [Board Wi-Fi setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Wi-Fi.html) · [Firmware updates](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home-Firmware-Updates.html)

![WREN Board](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/blob/main/Datasheets%20and%20Information/WREN%20-%20Board.png)

[Home app](#wren-c5-home-and-the-android-app) · [Home Assistant](#home-assistant-and-esphome) · [RS485 and DMX](#rs485-and-dmx) · [Hardware and installation](#hardware-and-installation)

## WREN C5 Home and the Android app

### Which firmware comes with new WREN C5 boards?

New boards ship with WREN C5 Home firmware. It supports the wired controls, direct Bluetooth LE control from Android, and optional Home Assistant control. For a manual installation or recovery, choose the binary that matches your hardware revision. [Firmware and flashing guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board)

### Where do I get the Android app?

Anyone with a compatible Android phone or tablet is welcome to request early access. [See how to request access, opt in and install](https://docs.ditronix.net/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home#android-early-access).

### Do I need Wi-Fi to use the app or the wired handset?

The Android app connects directly to the board over Bluetooth LE. The original wired controls also work without Wi-Fi. Connect the board to Wi-Fi when you want to use Home Assistant. [WREN C5 Home quick start](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html)

### How do I tell my boards apart in the app?

Select a board by its short ID, then set a name such as **Chair 1** in **Configuration**. The short ID identifies the board even if you change its display name. A name and an RS485 address serve different purposes.

### Can I switch between handset icons and text buttons?

Yes. **Show handset icons** in **Configuration** switches between the illustrated recliner controls and the motor Up/Down labels. The text labels suit other uses, such as a greenhouse vent.

### Which app should I use for Windows or development?

The BLE Demo provides Android and Windows tools for bench testing and board bring-up with matching Demo firmware. A Home-compatible Windows app is in development. Home users can also control the board from a browser through Home Assistant. [Compare BLE Demo and Home](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code#ble-demo-and-home-feature-comparison)

## Home Assistant and ESPHome

### How do I add WREN C5 Home to Home Assistant?

In the Android app, open **Configuration → Board Wi-Fi setup** (called **Wi-Fi setup for Home Assistant** in earlier builds), then scan a Wi-Fi QR code or enter the network details manually. In Home Assistant, go to **Settings → Devices & services** and select **Add** on the WREN card under **Discovered**. [Quick-start instructions](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html#quick-start)

### What does the WREN device show in Home Assistant?

The ESPHome integration exposes motor controls, board status and diagnostics such as supply voltage, board temperature and the saved RS485 address. Use the Home Assistant dashboard in a browser or the Home Assistant app on Android, iPhone or iPad. [Home Assistant and ESPHome guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

### How do I update WREN C5 Home firmware?

With OTA-enabled firmware and Wi-Fi, the board checks for updates automatically. To install an available release, select **Update** under **WREN C5 Home Firmware** in Home Assistant while the motors are stopped. [Firmware update options](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html#firmware-update-options) Boards running **1.2612.1** need one USB flash to enable OTA. [USB flashing instructions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/tree/main/Code/WREN%20C5%20Home/WREN%20ESP32-C5%20Home%20Board#before-you-flash)

### Do I need to write ESPHome YAML?

WREN C5 Home already has the ESPHome integration built in. Developers can also build custom firmware from the YAML examples and choose which controls and diagnostics to expose. MQTT would be a custom firmware route. [Factory firmware and YAML development routes](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html)

## RS485 and DMX

### How do I enable RS485 and assign an address?

Connect to the board in the WREN C5 Home Android app. In **Configuration**, enter an unused address from **2 to 126**, tap **Save**, and set **Port** to **RS485**. The address is stored on the board. Use a unique address for each board on the bus. The port is Off by default. [RS485 setup with screenshot](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html#enable-rs485-from-the-android-app)

### What does the RS485 ALIVE message tell me?

The bench firmware sends a text announcement at **9,600 baud, 8N1** when RS485 is enabled or its active address changes. It identifies the board and reports the configured address, interface MAC addresses, and firmware and hardware versions. [RS485 control guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html)

### Can RS485 run a row of cinema chairs as a group?

RS485 provides the shared wiring and selectable board addresses. The linked-chair motion commands, group addressing and coordinator are still provisional. Each chair keeps its own wired controls. [Cinema wiring and draft commands](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/RS485-Control.html#control-a-row-of-home-cinema-recliners)

### Can I control WREN C5 over DMX today?

DMX is greyed out in the current WREN C5 Home app. The proposed DMX512 mode uses the same physical interface as RS485 and reserves two channels per chair for action and arming. [DMX profile and RS485 command comparison](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/DMX-Control.html)

## Hardware and installation

### Are the chair, or remote wired handset, buttons captured and still used?

Yes, all existing buttons are captured and used in exactly the same way as they are now.

The buttons on the chair, or remote wired handset, are fed into the **WREN** board and will work in the same way as they do now but with additional functionality.

An example is to double tap and force the chair into an upright position, or even to fully extend, ready for your home cinema experience.

### Can you add multiple pressing of buttons, to add additional functionality?

Yes, you can treat the chair buttons, as if they are just 'tactile buttons' on inputs to an MCU.

This means you could detect singe, double etc. pressing of buttons and the **WREN** firmware can detect these and add functionality as needed.

### Can the **WREN** work on an electric bed?

Yes, any equipment that has a linear motor, or two, can use the **WREN** board.

As the board operates from up to 48V, it allows a wide range of uses.

### Does **WREN** provide smooth motor control?

Yes, **WREN** linear motor control electronics for safety and quality control, as opposed to using a low cost relay control.

This means the **WREN** safely senses the linear motor movement for over-loading, over-current, over-temperature etc.

### Where do I put the **WREN**?

As the **WREN** board itself is small, and is design to fit inside an enclosure, the **WREN** is safely tucked away under the chair.

### Can I program the **WREN** board in Arduino IDE?

Yes, the **WREN** board can be thought of as an ESP32-C5 SDK developer board, so you can use any development platforms like Arduino IDE, Platform IO, ESPHome, Espressif IoT Development Framework (ESP-IDF) etc.

### When developing code for the **WREN**, can the board run from USB 5V?

Yes, the board can run from USB 5V, and/or, the DC from the chair.

You can safely have both connected, as the supplies are isolated via diodes on board.

### Does **WREN** require a Power Supply?

No additional power supply is required. **WREN** takes it’s DC power from the existing recliner 24V, or 29V, DC Power Supply, through the DIN connector.

### My recliner uses side of chair buttons, which has a USB charging socket built in. Will these still work?

Yes, both the existing chair buttons, and USB charging socket, will still work when **WREN** is plugged in.

### Will **WREN** work with any recliner?

**WREN** has been successfully tested on a large number of recliners, based on the standard (OKIN type), 5 pin DIN connector. 

For this reason, **WREN** controller should work on all 24V/29V one, and two, motor recliners.

### Do I need to unplug the **WREN** at night to save power?

The **WREN** is designed to be safely left plugged in, so no, you do not need to unplug. 

**WREN** is a very low power device, much the same as other Home Automation devices like Google Home or Alexa.

### Will fitting a **WREN** invalidate my chair warranty?

Fitting a **WREN** is simply unplugging an existing in-line DIN connector and placing the **WREN** in line. For this reason, no modifications, are made to your recliner. 

Much like if you unplugged the side of chair controls and plugged in a hand controller. 

No damage can be caused to the chair motors through using a **WREN**.

### Is **WREN** safe to leave connected?

**WREN** incorporates electrical, and thermal, safety devices which shutdown, or disables, the controller upon an issue such as a motor fault, or unusual temperature increase.

### Where are the **WREN** products made?

The **WREN** is Designed and Made in Great Britain.

### Can I make my Electric Recliner go upright if the door bell rings?

Yes, you could in theory do this quite easily. 

You may require a home automation, smart door bell. Then setup a scenario, or automation, within your home automation to send an upright command to **WREN**.

Home Assistant can be used for this.

### I want to control a 12V DC Linear Motor, will **WREN** work with this?

**WREN** has been designed to work from 12V to 48V DC. Whatever the input voltage, the motor drive output voltage will follow. 

For this reason, you can safely use **WREN** to control your 12V Linear Motor. Do though check the maximum current requirements for your motor, as **WREN** is limited (for safety reasons), to 2.8A per motor.

### Can I have different input voltage control, to the motor output voltage?

**WREN** has been design to completely and safely isolate the input and output. 

For this reason, you could for example, run **WREN** from a standard 24V, or 29V, DC supply reclining chair and provide a controller voltage to the input, anywhere from 12V to 48V.

### My mains voltage is different to Europe, will **WREN** still work?

For safety reasons, reclining chairs operate on DC power, via an AC mains power supply often strapped under the chair base. 

For this reason, **WREN** will work anywhere in the World.

### Could I manually control multiple **WREN**s from a single hand controller?

As the **WREN** controller completely isolates the input and output, you could easily electrically parallel the inputs (excluding the power pin), and safely control any number of **WREN**'s from a single hand controller.

### My Heated Massage Recliner has a 8 pin connector, will **WREN** work?

**WREN** has been designed for the standard 5 pin DIN connection. 

It is possible though, with a custom adaptor cable, **WREN** could still work with your chair. However, as we are not familiar with your chair details, we cannot unfortunately assist without further information. 

Please feel free to provide information to us.

### Will my reclining chair hand controller still work with **WREN**?

Yes, your hand controller will still work. 

You would simply plug **WREN** inline with the reclining chair hand controller connector.

### I have a very old mains powered electric reclining chair, will **WREN** work with this?

For safety reasons, reclining chairs operate on DC power, via power supply often strapped under the chair base. 

For this reason, whilst your electric reclining chair is mains powered, the actual motor(s), and controls, all operate on low voltage, often 24V or 29V DC. For this reason, it is quite probable that **WREN** will work with your recliner. 

You will need to research under the chair and find the 5 pin DIN connector (often cable tied).

### I am a developer. Is it safe for me to use the **WREN** SDK, without a case?

**WREN** only operates on low voltages, typically 24V or 29V DC. 

No high voltages, or mains, will ever be present on **WREN**, so yes, it would be safe to use the **WREN** without a case. 

Please be mindful though, that you do not short any parts of the SDK PCB, as this may damage the board and it will obviously not be covered under warranty in such cases.

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Firmware functions and safety](WREN-C5-Firmware) · [Home Assistant setup](WREN-C5-Home-Assistant)
