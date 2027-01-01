# T-HaLow assembly and order checklist

## Service selection

For ten boards, start with **Economic PCBA, single boards, top-side placement**, two-layer 1.6 mm FR-4 and green mask. The 76.16 × 111 mm board falls within the [published Economic assembly options](https://jlcpcb.com/capabilities/pcb-assembly-capabilities). Check lead-free HASL and ENIG quotes. ENIG gives a flat finish for the 0.50 mm socket pitch. Verify part eligibility and available finishes at checkout.

## Tooling and component fit

* Economic assembly requires [two or three tooling holes](https://jlcpcb.com/help/article/how-to-add-tooling-holes-for-pcb-assembly-order). JLCPCB can add these during production preparation. If specifying them yourself, use 1.152 mm round NPTHs with 0.148 mm radial mask expansion, widely separated near corners. Avoid tracks, pads and the module envelope. Review any new holes in the production preview, especially near the top-left fan-out.
* J1’s two locating holes and H1 have mechanical functions. Keep them distinct from assembly tooling. Economic assembly generally needs no customer-added rails or optical fiducials. Standard assembly requires both. For Standard, use [JLCPCB’s rail and fiducial guide](https://jlcpcb.com/help/article/how-to-add-edge-rails-fiducials-for-pcb-assembly-order) or request supplier-added features. The guide specifies rails at least 5 mm wide and recommends 1 mm copper fiducials with 2 mm mask openings.
* T-HaLow J1 uses [TE 2199230-5](../datasheets/C4827729-2199230-5/). Verify 1.10 and 1.60 mm NPTHs on 20 mm centres, with the smaller hole at the left. Check the drawing’s ±0.05 mm hole tolerance with the assembler. Confirm the 2.48 mm module support height, 79.75 mm J1-to-H1 offset and component clearance on a physical sample. The generic carrier still has the original 1.80 mm right hole. Check its selected socket separately.
* Fit two [29-pin vertical strips](../datasheets/C49569652-2011-1X29G00SB/) at J2 and J3 and one [four-pin strip](../datasheets/C49569627-2011-1X04G00SB/) at J4. Confirm all three through-hole headers are selected for soldering. The module, screw and standoff are separate from the four connector placements.

## File checks

1. Run the [board checks](audit.md) and inspect the final 1:1 silkscreen. Review copper, mask, paste and both drill files in a Gerber viewer. Check a single closed outline and verify that H1 and both socket locators land correctly.
2. Export Gerbers and metric Excellon drills using one origin. [JLCPCB’s KiCad guide](https://jlcpcb.com/help/article/how-to-generate-gerber-and-drill-files-in-kicad-9) illustrates absolute coordinates. The [existing T-HaLow package](../../kicad_t-halow/jlcpcb/) uses the lower-left plot origin for Gerbers, drills and placement. Keep all three aligned.
3. Upload the fabrication ZIP, then the one-board BOM and CPL separately. Follow [JLCPCB’s KiCad 10 BOM and placement guide](https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad). Confirm four designators and three distinct LCSC numbers. Ensure H1 is excluded.
4. Verify centres against the actual holes and paste. The three strips use the midpoint between end pads. Their KiCad origins are at pin 1. Check 62 header drills and 69 socket paste apertures, including the two mounting tabs. Confirm rotation in the assembly preview. J1 opens toward H1, the small peg sits left, and header pin 1 is at the top.
5. Check the [assembly preview and parts selection](https://jlcpcb.com/help/article/common-pcba-after-sales-issues-and-faq) before approving the order. A fabrication check cannot establish high-speed USB or RMII performance. The USB lines on this breakout go to opposite headers.
