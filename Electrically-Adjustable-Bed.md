# Electrically adjustable bed

WREN C5 Home can add Bluetooth and Home Assistant control to a compatible electrically adjustable bed while keeping its original buttons or wired handset. Depending on the bed, one or two low-voltage DC actuators can raise and lower sections such as the head and foot.

![WREN C5 electric bed control with the original handset, Home Assistant, ESPHome, voice control, and a compatibility checklist](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-electric-bed-compatibility-rounded.svg)

## Check the connector first

Beds may use a **5-pin DIN**, an **8-pin DIN**, or another connector. Check the exact bed model for its pinout, DC supply voltage, motor current, number of actuators, and control signals before fitting WREN. Connector shape and pin count alone do not establish compatibility. A compatible electrical interface may still need a suitable adapter.

## What the connector carries

In a compatible inline setup, the connector can supply low-voltage DC power to WREN and carry signals from the original buttons or handset. WREN reads those signals and controls the supported actuators. Verify which pins carry power and control on your model.

Disconnect mains power and any backup battery before unplugging or reconnecting the bed wiring.

## Wiring and controls in practice

<img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/adjustable-bed-wiring-examples.jpg" width="820" alt="Three supplied photographs showing a cable join, under-frame wiring and a built-in control panel">

From left to right, the photos show an inline cable join, a wider view of the under-frame wiring, and a built-in button panel. Use the bed and control-box labels to identify the parts on your own model.

## Handset and control-box examples

| Casa profiling-bed handset | Functions listed by the supplier |
| --- | --- |
| Eight-function | Backrest, knee-break and lower-leg adjustment. |
| Eight-function swipe | The same adjustments with a magnetic-key lockout. |
| Nine-function swipe | Adds anti-Trendelenburg positioning to the swipe handset. |

The cited Casa replacement handset uses a **13-pin** connector. Other replacement handset listings describe **8-pin** connections, but compatibility depends on the exact control box and handset part number. Confirm whether the connector serves the handset, an actuator or another accessory before checking the pinout. [Casa handset specifications](https://www.medicalsupplies.co.uk/handset-for-casa-profiling-beds.html)

## Finding model documentation

Start with the bed maker or supplier, then use the separate handset, actuator and control-box labels to find the relevant manuals. Examples from the supplied list include [Willowbrook](https://willowbrook.co.uk/adjustable-beds/), [Adjustable Bed Factory](https://www.adjustablebedfactory.com/), [Adjustamatic](https://www.adjustamatic.co.uk/), [Adjust-A-Bed](https://www.adjust-a-bed.co.uk/) and [Leggett & Platt](https://leggett.com/ispa/adjustable-beds). These are starting points for identifying a model and its parts. WREN compatibility must be checked for the exact bed and control system.

[WREN DIN wiring reference](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-DIN-Connections) · [Electric recliner connector guide](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Electric-Recliner-Chair-Connector) · [WREN C5 Home setup](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/WREN-C5-Home)
