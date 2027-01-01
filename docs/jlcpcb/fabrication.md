# Fabrication rules for the breakout boards

## T-HaLow four-layer stack

Revision C extends the top edge by 24 mm. Use nominal 1.6 mm [JLC04161H-3313](https://jlcpcb.com/impedance) and verify the actual materials with the manufacturer. The KiCad stack uses 0.035 mm outer copper, 0.0994 mm 3313 prepreg on each side, 0.0152 mm inner copper and a 1.265 mm core. Dielectric properties in the project are estimates.

| Layer | Function |
| --- | --- |
| F.Cu | Components, M.2 fan-out, port connections and ground fill |
| In1.Cu | Ground fill with VBUS and three switched header routes |
| In2.Cu | Ground plane for the long USB runs |
| B.Cu | Native USB pairs, three switched header routes and ground fill |

The long USB runs use 0.20 mm tracks with 0.30 mm nominal edge separation. The spacing changes at the launches and in the High-Speed length adjustment. Check the 90 Ω differential target with JLCPCB using the selected stack, mask and adjacent ground fill. These dimensions have not been impedance certified. Review any width or gap changes in KiCad before fabrication. The generic carrier retains its two-layer construction.

## Common fabrication checks

Use the [JLCPCB capabilities table](https://jlcpcb.com/capabilities/pcb-capabilities) for the production limits below. The last column gives local design choices for these boards. Leave extra space where density permits. A fabrication minimum says little about acceptable current, voltage drop or signal integrity.

## Copper and drilling

All dimensions are in mm. Clearances are edge to edge. Set the global constraints in KiCad under **Board Setup → Design Rules → Constraints** and use the net classes for normal routing values.

| Feature | JLCPCB guidance for this process | Suggested project target |
|---|---|---|
| Track width / spacing, 1 oz | 0.10 / 0.10 minimum | 0.20 / 0.20 for signals, wider for supplies |
| Pad to unrelated track | 0.10 minimum | 0.20 or more |
| Different-net SMD pads | 0.15 gap, minimum pad 0.25 × 0.25 | Retain J1’s 0.30 × 1.55 pads on 0.50 pitch, giving 0.20 gaps |
| Routed edge to copper | 0.20 minimum, regular outline tolerance ±0.20 | 0.50 including filled zones |
| V-score to copper | 0.40 minimum | Use a routed outline here. Recheck panel edges if switching processes |
| Via drill / overall diameter | 0.15 / 0.25 minimum under ordinary two-layer options, drill ≥0.20 preferred | 0.30 / 0.60 normally, 0.30 / 0.55 for socket escape |
| Component plated hole annulus | 0.25 recommended, 0.18 absolute minimum for two layers at 1 oz | ≥0.25 radial ring. The headers give (1.70 − 1.00) / 2 = 0.35 |
| Via drill to via drill | 0.20 minimum | ≥0.25 |
| Component hole to component hole | 0.45 minimum | ≥0.45. Check separately if the global rule allows closer vias |
| Via drill or non-plated hole to unrelated track | 0.20 minimum | ≥0.25 |
| Plated component hole to unrelated track | 0.28 minimum, 0.35 recommended | Aim for 0.35. Apply a separate check for component holes |
| Separate parallel tracks on the same net | 0.25 spacing | Merge adjacent supply copper where appropriate. Inspect gaps visually |

A single KiCad hole rule covers several cases. A global 0.35 hole-to-copper constraint can overconstrain via fan-out. Likewise, applying a 0.25 component annulus to vias would reject the existing vias. Use feature-specific checks or separate review passes.

JLCPCB gives a finished component-hole tolerance of −0.08 / +0.13 and hole position tolerance of ±0.075. A nominal 1.00 plated header hole can therefore finish at 0.92. Check the maximum pin diagonal, plating and the connector manufacturer's drawing before substituting a header. See [JLCPCB’s explanation of pad holes and vias](https://jlcpcb.com/help/article/difference-and-tolerance-explanation-between-via-and-pad-holes).

## Solder mask and legend

| Feature | Published guidance | Suggested project target |
|---|---|---|
| Mask expansion | 1:1 opening supported, ≥0.09 from opening to neighbouring trace | 0.00 expansion. Verify the plotted openings |
| Mask bridge at 1 oz | 0.10 green, 0.13 black or white | ≥0.10 green. J1 gives 0.20 nominally |
| Silkscreen text | Height ≥1.00, stroke ≥0.15 | 1.00 / 0.15 minimum. Prefer 1.20 / 0.18 where space allows |
| Printed lines | Width ≥0.15 | Check footprint artwork as well as text |
| Pad to silkscreen | 0.15 minimum | Allow 0.20 around exposed pads where possible |

For equal mask expansion on adjacent pads, the remaining mask bridge is the copper gap minus twice the expansion. At J1, adding 0.05 on each side would reduce the 0.20 bridge to 0.10. Inspect the mask and paste layers independently. Keep ordinary vias outside exposed solder lands and check tenting on both faces.

The [JLCPCB SMT spacing guide](https://jlcpcb.com/help/article/minimum-spacing-for-smd-components) covers placement and rework access between parts. Use the connector drawing for the spacing of pins within J1.

See the [USB routing limits](../../kicad_t-halow/USB.md#kicad-routing-constraints) for per-port skew, length and fan-out allowances.
