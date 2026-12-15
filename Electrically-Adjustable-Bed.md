# Electrically adjustable bed

WREN C5 Home can add Bluetooth and Home Assistant control to a compatible electrically adjustable bed while keeping its original buttons or wired handset. Depending on the bed, one or two low-voltage DC actuators can raise and lower sections such as the head and foot.

![WREN C5 electric bed control with the original handset, Home Assistant, ESPHome, voice control, and a compatibility checklist](https://raw.githubusercontent.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/main/Datasheets%20and%20Information/wren-c5-electric-bed-compatibility-rounded.svg)

## Check the connector first

Beds may use a **5-pin DIN**, an **8-pin DIN**, or another connector. Check the exact bed model for its pinout, DC supply voltage, motor current, number of actuators, and control signals before fitting WREN. Connector shape and pin count alone do not establish compatibility. A compatible electrical interface may still need a suitable adapter.

## What the connector carries

In a compatible inline setup, the connector can supply low-voltage DC power to WREN and carry signals from the original buttons or handset. WREN reads those signals and controls the supported actuators. Verify which pins carry power and control on your model.

Disconnect mains power and any backup battery before unplugging or reconnecting the bed wiring.

## Wiring and controls in practice

<img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/adjustable-bed-wiring-examples.jpg" width="100%" alt="Three supplied photographs showing a cable join, under-frame wiring and a built-in control panel">

From left to right, the photos show an inline cable join, a wider view of the under-frame wiring, and a built-in button panel. Use the bed and control-box labels to identify the parts on your own model.

## Handset and control-box examples

<img src="https://raw.githubusercontent.com/wiki/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/images/adjustable-bed-handset-examples.jpg" width="100%" alt="From left to right: Arjo Contura 480 eight-pin plug, Arjo Enterprise ACPHNE14-20 controller, Casa eight-button handset, and an eight-pin hospital bed handset">

These examples show different handset and connector designs. Check the exact part number and control box before using a replacement or planning a WREN installation.

| Casa profiling-bed handset | Functions listed by the supplier |
| --- | --- |
| Eight-function | Backrest, knee-break and lower-leg adjustment. |
| Eight-function swipe | The same adjustments with a magnetic-key lockout. |
| Nine-function swipe | Adds anti-Trendelenburg positioning to the swipe handset. |

The cited Casa replacement handset uses a **13-pin** connector. Other replacement handset listings describe **8-pin** connections, but compatibility depends on the exact control box and handset part number. Confirm whether the connector serves the handset, an actuator or another accessory before checking the pinout. [Casa handset specifications](https://www.medicalsupplies.co.uk/handset-for-casa-profiling-beds.html)

## Published connector examples

These references cover specific handsets, control boxes or ports. Match the exact part number and connector view before using a pin assignment.

| Example | Documented connection | What the source establishes |
| --- | --- | --- |
| Richmat HJH5 replacement | 5-pin wired handset | The replacement listing specifies five pins for the HJH5. It gives no individual pin functions. [Replacement listing](https://fruhdi.com/products/adjustable-bed-richmat-hjh5-5-pin-wired-remote-hand-control-replacement) |
| Joerns HD2 replacement, part 134-112C | 8-pin RJ45-style handset | The parts supplier identifies the connector and part number. It gives no pin functions. [Joerns parts listing](https://www.mpsource.com/brand/joerns/page/2/) |
| Casa profiling-bed replacement handset | 13-pin handset connector | The supplier specifies the pin count and handset options. It gives no pin functions. [Casa handset specifications](https://www.medicalsupplies.co.uk/handset-for-casa-profiling-beds.html) |
| LINAK HB80 handset family | DIN, Mini-Fit, or 10-pin modular, depending on ordering code | LINAK lists the matching control-box families and analogue or OpenBus variants. Check the full handset code. [HB80 datasheet, p. 6](https://cdn.linak.com/-/media/files/data-sheet-source/en/control-hb80-data-sheet-eng.pdf#page=6) |
| FLEXX PB100 with Richmat control box | Separate head- and foot-motor connections | The assembly diagram shows which motor connects where. It gives no individual contact assignments. [PB100 manual, p. 11](https://images.thdstatic.com/catalog/pdfImages/40/402f8d8e-580d-477f-b324-fb26b46b527e.pdf#page=11) |

### Worked example with numbered pins

LINAK publishes the following analogue channel functions when comparing **CA30/CA40** and **CB6P2** with the **MJB5 Plus AOC**. The same pin numbers can serve different channels depending on the control box. The source separately lists ground and permanent supply for MJB5 AOC ports 4 and 5. Use its connector drawings and port-specific notes when identifying those contacts. [LINAK accessories manual, p. 104](https://cdn.linak.com/-/media/files/user-manual-source/en/medline-careline-accessories-user-manual-eng.pdf#page=104)

| Pins | CA30/CA40 | CB6P2 |
| --- | --- | --- |
| 3 and 4 | Channel 1 in and out | Channel 1 in and out |
| 5 and 6 | Channel 3 in and out | Channel 2 in and out |
| 7 and 8 | Channel 2 in and out | Channel 3 in and out |
| 9 and 10 | Channel 4 in and out | Channel 4 in and out |

The channel numbers describe the control interface. Check the bed documentation to determine which mechanism each channel operates and whether the interface is suitable for WREN.

## Finding model documentation

Start with the bed maker or supplier, then use the separate handset, actuator and control-box labels to find the relevant manuals. Examples from the supplied list include [Willowbrook](https://willowbrook.co.uk/adjustable-beds/), [Adjustable Bed Factory](https://www.adjustablebedfactory.com/), [Adjustamatic](https://www.adjustamatic.co.uk/), [Adjust-A-Bed](https://www.adjust-a-bed.co.uk/) and [Leggett & Platt](https://leggett.com/ispa/adjustable-beds). These are starting points for identifying a model and its parts. WREN compatibility must be checked for the exact bed and control system.

[WREN DIN wiring reference](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-DIN-Connections.html) · [Electric recliner connector guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Electric-Recliner-Chair-Connector.html) · [WREN C5 Home setup](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/WREN-C5-Home.html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related guides

[Linear Motors](Linear-Motors) · [Bench safety and lockout](Bench-Safety-Circuit-Testing)
