# T-HaLow P4 breakout assembly

## Before ordering

* Fit [TE 2199230-5](../../docs/datasheets/C4827729-2199230-5/) at J1 (C4827729). The 4.2 mm B-key socket uses 1.10 and 1.60 mm non-plated holes on 20 mm centres. Confirm the supplier can hold the drawing’s ±0.05 mm hole tolerance. The [3D preview](../assembly.png) uses the same-geometry 2199230-3 model. See [alternatives](../../docs/datasheets/M2-sockets.md).
* Match the H1 support to the 2.48 mm nominal module underside height. Verify module clearance and the standoff against the actual T-HaLow board. H1 is a 2.2 mm plated hole 79.75 mm from the socket footprint origin toward the far end of the board. Both centres sit 37.5 mm from the left edge, 0.58 mm left of centre in the front view. The nominal gap between J4 and the 22 mm module is 4.09 mm. The mounting hardware and module are supplied separately.
* This is a prototype breakout. Leave the [USB data and power links](../USB.md) open. Confirm the [JLC04161H-3313 stack and USB impedance](../../docs/jlcpcb/fabrication.md#t-halow-four-layer-stack) before ordering.

## JLCPCB upload

* Upload [the fabrication ZIP](t-halow-gerbers.zip) for 10 individual 76.16 × 135 mm boards, four layers, nominal 1.6 mm FR-4, 1 oz outer copper and 0.5 oz inner copper. Check that both inner Gerbers (.g1 and .g2) are present. Select top-side Economic PCBA if available. Include through-hole assembly.
* Upload [BOM.csv](BOM.csv) and [CPL.csv](CPL.csv) separately. Each describes one board. Do not multiply the placements by ten. Check 24 placements and ten distinct LCSC numbers. Confirm all four headers are included for soldering.
* Compare the placement preview with [the board render](../preview.png). With the title at the top, the B-key socket opens toward H1. The small peg is on the left. J2 (left) and J3 (right) are aligned 29-pin strips with 71.12 mm between rows. J4 is the four-pin strip immediately left of the socket. J2, J3 and J4 have pin 1 at the top. J4 runs VBUS, VDD3V3, GND, VBAT from top to bottom.
* J7, J8, J9 and J5 face out of the top edge from left to right. Check both pegs, four shield slots and rear solder tails on each. U1 and U2 have pin 1 at the upper right. J6 has pin 1 (GND) at the bottom. Leave JP4, JP8, JP12 and JP16 empty. All solder bridges must remain open and free of paste. See [UART wiring](../../docs/datasheets/T-HaLow_P4/README.md#carrier-usb-c-uart).
* Check the quoted price and stock before approval. [JLCPCB's KiCad upload guide](https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad) explains the import process.

## Pricing for ten boards

The [parts estimate](cost-10.csv) totals USD 28.23 for ten boards. The three native ports and six CC resistors account for USD 5.70. The USB adapter adds USD 7.44 including J6. The original connectors use the 1 January 2027 lookup. Adapter prices use the 31 December PCBParts JLCPCB snapshot with the ten-piece CH340C price. Confirm availability and [assembly fees](https://jlcpcb.com/help/article/pcb-assembly-price) at checkout. These totals exclude overage, loading fees, assembly, boards, shipping and taxes.

## Export notes

Gerbers, drills and placements use the lower-left plot origin in millimetres. The package contains 74 header holes (66 fitted and eight unpopulated) and 164 distinct paste positions including 69 at J1 and 12 per USB-C socket. H1 and JP2–JP16 are excluded from the BOM and placements.

* Use the midpoint of each header strip. The supplier rotations are 270° for J2–J4 and 90° for J6. J1 uses 0°.
* J7, J8, J9 and J5 use 180° and supplier origins at X 10.75, 26.75, 42.75 and 61.00 respectively, all at Y 130.40. This is 1.41 mm toward the board interior from the KiCad footprint origin. Check the mechanical features in the assembler preview.
* U1 and U2 use 180° relative to supplier footprints that start with pin 1 at the lower left. A raw KiCad export needs these origin and rotation corrections.

Request 90 Ω differential impedance for the [four USB pairs](../USB.md#kicad-routing-constraints) and confirm the JLC04161H-3313 stack and trace geometry before releasing the order.
