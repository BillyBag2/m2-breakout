# T-HaLow J1 socket options

JLCPCB stock and USD pricing checked 1 January 2027 at the ten-piece tier. All three entries were Extended parts eligible for Economic assembly. Only the first row is populated. Check current stock and pricing at checkout.

| TE B-key part | LCSC | Max height | Board to card underside | Contact gold | Stock | USD each | USD for 10 |
|---|---|---:|---:|---:|---:|---:|---:|
| [2199230-5](C4827729-2199230-5/) | C4827729 | 4.20 mm | 2.48 mm | 30 µin | 1,491 | 1.2188 | 12.188 |
| [2199230-3](C590859-2199230-3/) | C590859 | 4.20 mm | 2.48 mm | 15 µin | 5,334 | 1.3219 | 13.219 |
| [2199119-3](C590866-2199119-3/) | C590866 | 3.20 mm | 1.48 mm | 15 µin | 8,577 | 1.0664 | 10.664 |

See the [TE family guide, page 5](C590866-2199119-3/M.2-quick-reference.pdf) and [TE mechanical drawing](C590859-2199230-3/2199230-B3.pdf). Changing back to the 3.2 mm socket requires a shorter support, a new underside clearance check and verification of the locating holes.

## Footprint and 3D model

The T-HaLow [footprint](../../libraries/Breakout.pretty/TE_2199230-5_M.2_B_4.2mm.kicad_mod) follows the B-key drawing on sheet 3. The 1.10 and 1.60 mm non-plated holes are 20 mm apart. The positive X hole was previously 1.80 mm. The generic breakout retains its original footprint.

The [EasyEDA C4827729 record](https://easyeda.com/api/products/C4827729/components?version=6.4.19.5) supplies the [2199230-3 STEP geometry](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/41ae0cddb3584c35bfb8099f21eb2ebe). The [local model](../../libraries/Breakout.3dshapes/TE_2199230-3.step) represents the common housing and contacts. The BOM specifies the plating variant. The exact TE 2199230-5 STEP download was unavailable during the update.

KiCad model offset in mm is (0, 0.450895, 5.764105), with unit scale and zero rotation. This puts the solder feet on the carrier and the peg centres at X ±10 mm and Y −1.50 mm in model coordinates. The slot faces H1. Use the drawing’s 4.20 mm maximum height for enclosure checks rather than the model's 4.10 mm nominal body.

The seated card edge is 1.75 mm behind the peg line. For an 80 mm module, H1 is 1.50 − 1.75 + 80 = 79.75 mm from the footprint origin. Verify actual fit, insertion access and underside components with the module and mounting hardware. The [assembly render](../../kicad_t-halow/assembly.png) shows the carrier and connectors only.
