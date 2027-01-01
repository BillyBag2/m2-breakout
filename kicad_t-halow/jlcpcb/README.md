# T-HaLow P4 breakout assembly

## Before ordering

* Fit [TE 2199230-5](../../docs/datasheets/C4827729-2199230-5/) at J1 (C4827729). The 4.2 mm B-key socket uses 1.10 and 1.60 mm non-plated holes on 20 mm centres. Confirm the supplier can hold the drawing’s ±0.05 mm hole tolerance. The [3D preview](../assembly.png) uses the same-geometry 2199230-3 model. See [alternatives](../../docs/datasheets/M2-sockets.md).
* Match the H1 support to the 2.48 mm nominal module underside height. Verify module clearance and the standoff against the actual T-HaLow board. H1 is a 2.2 mm plated hole 79.75 mm from the socket footprint origin toward the far end of the board. Both centres sit 37.5 mm from the left edge, 0.58 mm left of centre in the front view. The nominal gap between J4 and the 22 mm module is 4.09 mm. The mounting hardware and module are supplied separately.
* This is a prototype breakout. The module USB data lines run to opposite headers and are not a controlled-impedance differential pair.

## JLCPCB upload

* Upload [the fabrication ZIP](t-halow-gerbers.zip) for 10 individual 76.16 × 111 mm boards, two layers, 1.6 mm FR-4, 1 oz copper. Select top-side Economic PCBA if available. Include through-hole assembly.
* Upload [BOM.csv](BOM.csv) and [CPL.csv](CPL.csv) separately. Each describes one board. Do not multiply the placements by ten. Check 15 placements and ten distinct LCSC numbers. Confirm all four headers are included for soldering.
* Compare the placement preview with [the board render](../preview.png). With the title at the top, the B-key socket opens toward H1. The small peg is on the left. J2 (left) and J3 (right) are aligned 29-pin strips with 71.12 mm between rows. J4 is the four-pin strip immediately left of the socket. J2, J3 and J4 have pin 1 at the top. J4 runs VBUS, VDD3V3, GND, VBAT from top to bottom.
* J5 faces out of the top edge. Check its two pegs, four shield slots and rear solder tails. U1 and U2 have pin 1 at the upper right. J6 has pin 1 (GND) at the bottom. Leave the two JP4 holes empty. Leave JP2 and JP3 unpopulated, open and free of paste. See [UART wiring](../../docs/datasheets/T-HaLow_P4/README.md#carrier-usb-c-uart).
* Check the quoted price and stock before approval. [JLCPCB's KiCad upload guide](https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad) explains the import process.

## Pricing for ten boards

The [parts estimate](cost-10.csv) totals USD 22.53 for ten boards. The USB adapter adds USD 7.44 including J6. The original connectors use the 1 January 2027 lookup. Adapter prices use the 31 December PCBParts JLCPCB snapshot with the ten-piece CH340C price. Confirm availability and [assembly fees](https://jlcpcb.com/help/article/pcb-assembly-price) at checkout. These totals exclude overage, loading fees, assembly, boards, shipping and taxes.

## Export notes

Gerbers, drills and placements use the lower-left plot origin in millimetres. The package contains 68 header holes (66 fitted and two unpopulated at JP4) and 116 distinct paste positions including 69 at J1 and 12 at J5. H1, JP2, JP3 and JP4 are excluded from the BOM and placements.

* Use the midpoint of each header strip. The supplier rotations are 270° for J2–J4 and 90° for J6. J1 uses 0°.
* J5 uses 180° and the supplier origin at X 61.00, Y 106.40. This is 1.41 mm toward the board interior from the KiCad footprint origin. Check the mechanical features in the assembler preview.
* U1 and U2 use 180° relative to supplier footprints that start with pin 1 at the lower left. A raw KiCad export needs these origin and rotation corrections.
