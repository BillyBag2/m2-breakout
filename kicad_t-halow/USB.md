# USB-C ports and link settings

With the [carrier](preview.png) title upright, the four USB-C sockets run from left to right as shown below. J7–J9 are wired as USB 2.0 **device** ports. Each has separate 5.1 kΩ pull-downs on CC1 and CC2. J5 is the existing USB-to-UART adapter. All ports share ground.

| Port | Function | D+ / D− on M.2 | Optional side header links, D+ / D− | VBUS solder link | Optional shunt |
| --- | --- | --- | --- | --- | --- |
| J7 | Full-Speed OTG, GPIO27 / GPIO26 | 55 / 56 | JP5 / JP6 | JP7 | JP8 |
| J8 | Serial/JTAG, GPIO25 / GPIO24 | 57 / 60 | JP9 / JP10 | JP11 | JP12 |
| J9 | High-Speed OTG, dedicated DP / DM | 61 / 62 | JP13 / JP14 | JP15 | JP16 |
| J5 | CH340C to J6 | Independent UART | See [C6 wiring](../docs/datasheets/T-HaLow_P4/README.md#carrier-usb-c-uart) | JP3 | JP4 |

## Using USB

* Leave all solder bridges open and shunt headers empty for initial inspection. Power the target separately or select one VBUS feed as described below.
* Use a data cable and configure the corresponding P4 peripheral. J7 and J9 need device firmware. The wiring does not provide host power switching, USB PD, or automatic role selection. Firmware and pin assignments determine which interfaces can be active together.
* Keep the two numbered D+ and D− bridges under each active port open. This disconnects the long tracks to J2 and J3. Unplugging a jumper wire at a side header alone would leave the trace attached.
* The native sockets have no dedicated VBUS sense circuit or added ESD protection. Verify attach and detach behaviour on the target, particularly with independent power. High-Speed operation remains untested.

## Using a side header instead

Disconnect power and unplug the corresponding USB cable. Bridge the numbered signal pads you need. The USB socket stays electrically connected, even in GPIO mode. Remove the solder with wick before returning to USB operation.

| Marking | Module signal | Solder bridge | Side header |
| --- | --- | --- | --- |
| 55 D+ | SPI_CLK | JP5 | J2 pin 11 |
| 56 D− | SPI_MOSI | JP6 | J3 pin 10 |
| 57 D+ | SPI_MISO | JP9 | J2 pin 10 |
| 60 D− | SD_CS | JP10 | J3 pin 8 |
| 61 D+ | OTG_DP | JP13 | J2 pin 8 |
| 62 D− | OTG_DM | JP14 | J3 pin 7 |

For all four SPI signals close JP5, JP6, JP9 and JP10. Leave J7 and J8 unplugged. The dedicated DP and DM contacts on pins 61 and 62 have no general-purpose GPIO function. See the [pinout](pinout.csv) and [schematic](schematic.pdf).

## Choosing a 5 V supply

**Select at most one VBUS source on the entire board.** J4 pin 1, M.2 pins 7 and 9 and the module’s own USB-C supply share VBUS. There is no reverse-current blocking. A closed link can backfeed an attached computer or charger.

* For independent module power, leave all 5 V links open. The native USB data pins remain connected. JP2 is the separate UART 3.3 V output link and should also remain open for normal use.
* To power from one carrier port, disconnect all power, then bridge its 5 V pads **or** fit a vertical 2.54 mm two-pin header and removable shunt at the parallel footprint. The three native 5 V bridges are below the matching empty header holes on the left of each socket. J5 uses the USB 5V / VBUS bridge at the UART border.
* Keep every other 5 V link open, leave the module USB-C port unplugged and disconnect any J4 VBUS source. Verify the selected port and cable can supply the total load including charging. Removing a shunt has no effect if the parallel solder bridge is closed.
* Check continuity with power removed before changing the source. With no links fitted, each USB-C supply should be separate from J4 pin 1.

## Prototype checks

Test one port at a time in both cable orientations. Check the negotiated speed on the host and transfer data under load. Check J8 programming and debug access with the selected P4 configuration. Verify the [four-layer stack and impedance](../docs/jlcpcb/fabrication.md#t-halow-four-layer-stack) with the fabricator before relying on 480 Mbit/s operation.

## KiCad routing constraints

The [project](t-halow.kicad_pro) assigns the eight USB data nets to the **USB 90 ohm** differential profile. Route at 0.20 mm width and 0.30 mm edge gap. F.Cu references In1.Cu and B.Cu references In2.Cu. Keep the six HDR nets beyond the open links outside these classes.

The [custom rules](t-halow.kicad_dru) use the following project limits in mm. Skew is the absolute difference in KiCad net lengths, including via height and branches. These are layout budgets for this carrier.

| Port and class | D+ / D− nets | Measured skew | Max skew | Max length per net | Max uncoupled | Max gap including fan-out |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| J9 USB_HS | HS_P / HS_N | 0.005 | 0.5 | 55 | 21 | 2.25 |
| J7 USB_FS | FS_P / FS_N | 1.669 | 2 | 65 | 16 | 0.91 |
| J8 USB_JTAG | JTAG_P / JTAG_N | 1.794 | 2 | 60 | 16 | 0.91 |
| J5 USB_UART | UART_P / UART_N | 6.386 | 7 | 16 | 14 | 0.56 |

The 0.20 mm minimum gap and maximum gaps apply across each pair. The upper limits accommodate the connector fan-out and J9 tuning jog. Inspect the long runs separately for the nominal 0.30 mm gap and continuous ground underneath. J5 has a separate skew allowance because D+ wraps around the CH340C pads. Keep this exception local to J5.

Before ordering, confirm the 90 Ω differential target against the actual [JLCPCB stack](../docs/jlcpcb/fabrication.md#t-halow-four-layer-stack). A clean geometry check cannot establish the manufactured impedance or USB compliance.
