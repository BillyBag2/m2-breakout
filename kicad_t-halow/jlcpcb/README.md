# T-HaLow P4 breakout assembly

## Before ordering

* Fit [TE 2199230-5](../../docs/datasheets/C4827729-2199230-5/) at J1 (C4827729). The 4.2 mm B-key socket uses 1.10 and 1.60 mm non-plated holes on 20 mm centres. Confirm the supplier can hold the drawing’s ±0.05 mm hole tolerance. The [3D preview](../assembly.png) uses the same-geometry 2199230-3 model. See [alternatives](../../docs/datasheets/M2-sockets.md).
* Match the H1 support to the 2.48 mm nominal module underside height. Verify module clearance and the standoff against the actual T-HaLow board. H1 is a 2.2 mm plated hole 79.75 mm from the socket footprint origin toward the far end of the board. Both centres sit 37.5 mm from the left edge, 0.58 mm left of centre in the front view. The nominal gap between J4 and the 22 mm module is 4.09 mm. The mounting hardware and module are supplied separately.
* This is a prototype breakout. The USB data lines run to opposite headers and are not a controlled-impedance differential pair.

## JLCPCB upload

* Upload [the fabrication ZIP](t-halow-gerbers.zip) for 10 individual 76.16 × 111 mm boards, two layers, 1.6 mm FR-4, 1 oz copper. Select top-side Economic PCBA if available. Include through-hole assembly.
* Upload [BOM.csv](BOM.csv) and [CPL.csv](CPL.csv) separately. Each describes one board. Do not multiply the placements by ten. Check the three distinct LCSC numbers and confirm all three headers are included for soldering.
* Compare the placement preview with [the board render](../preview.png). With the title at the top, the B-key socket opens toward H1. The small peg is on the left. J2 (left) and J3 (right) are aligned 29-pin strips with 71.12 mm between rows. J4 is the four-pin strip immediately left of the socket. All header pin 1 pads are at the top. J4 runs VBUS, VDD3V3, GND, VBAT from top to bottom.
* Check the quoted price and stock before approval. [JLCPCB's KiCad upload guide](https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad) explains the import process.

## Pricing for ten boards

[Live JLCPCB lookup, 1 January 2027](cost-10.csv) gives USD 15.092 for the 40 connectors before any production overage. All three part types were Extended and Economic eligible at lookup. The three WingTAT headers share a [family drawing](https://pcbparts.dev/mcp/datasheet/C49569652).

An illustrative Economic assembly estimate using the [published fee table](https://jlcpcb.com/help/article/pcb-assembly-price) is USD 48.86 including components, assuming USD 8.18 setup, 1.53 stencil, 3.58 hand-soldering labour, three loading fees at 3.07, 690 SMT joints at 0.0016 and 620 manual joints at 0.0164. Actual loading fees, assembly process and minimum charges depend on checkout. Excludes bare boards, extra parts, shipping, taxes and hardware.

## Export notes

KiCad 10 checks passed for this revision. The fabrication and placement files share a bottom-left origin in millimetres. Header placements use the midpoint of the first and last pins, with 270° rotation relative to the supplier library. J1 uses 0°. All 69 paste apertures and 62 header holes matched the transformed library pad centres within 0.015 mm. Re-export and recheck after any design or part change. A raw KiCad position export uses the pin 1 origin on these headers.
