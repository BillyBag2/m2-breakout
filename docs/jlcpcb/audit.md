# KiCad manufacturing audit

Rechecked both projects on 1 January 2027 with KiCad 10.0.9 after updating the designs and rules. The baseline was revision `d30afeb`. See [fabrication rules and sources](fabrication.md) for the published limits.

## Results

| Check | Generic B-key | T-HaLow |
|---|---:|---:|
| DRC findings with saved settings | 0 | 0 |
| Unconnected items / schematic mismatches | 0 / 0 | 0 / 0 |
| Minimum routed track width | 0.20 mm | 0.20 mm |
| Smallest gap between component drill edges | 1.54 mm | 0.805 mm |
| Via count | 0 | 80 |
| Smallest gap between via drill edges | N/A | 0.568 mm |
| Header drill / pad diameter | 1.00 / 1.70 mm | 1.00 / 1.70 mm |
| Labels corrected | 134 | 155 |
| Remaining undersized labels | 0 | 0 |
| Connector graphics widened | 22 | 28 |
| ERC errors and warnings | 0 | 0 |

The [before and after CSV](silkscreen.csv) records each corrected label once. Generic pin numbers on both faces now use 1.00 mm height with the original 0.152 mm strokes. T-HaLow uses 1.00 mm height and 0.15 mm strokes for the affected labels. Both projects reference [local connector footprints](../../libraries/README.md) with 0.15 mm front legend lines.

The regenerated T-HaLow ZIP has a minimum front legend line aperture of 0.15 mm. The USB-C UART revision adds J5 shield slots and locating holes, plus J6 and the UART circuitry. The placement check matched 68 header holes (66 fitted and two unpopulated at JP4) and 116 distinct paste positions. JP2 and JP3 have no paste. Two 0.40 mm drilled vias route the optional VBUS feed on the bottom layer under J1. Review the [supplier placement corrections](../../kicad_t-halow/jlcpcb/README.md#export-notes) before ordering.

## Saved project rules

| KiCad constraint | Previous (mm) | Current (mm) |
|---|---:|---:|
| Minimum clearance | 0.18 | 0.20 |
| Minimum track width | 0.18 | 0.20 |
| Hole to copper | 0.25 | 0.28 |
| Copper to edge | 0.50 | 0.50 |
| Hole to hole | 0.25 | 0.25 |
| Minimum via diameter | 0.50 | 0.55 |
| Minimum annulus | 0.10 | 0.125 |
| Silkscreen clearance | 0.00 | 0.15 |
| Silkscreen text height | 0.80 | 1.00 |
| Silkscreen text thickness | 0.08 | 0.15 |
| Default silk line and text stroke | 0.10 | 0.15 |

The [generic rules](../../kicad_project/breakout.kicad_dru) and [T-HaLow rules](../../kicad_t-halow/t-halow.kicad_dru) set 0.45 mm between component drills, 0.25 mm plated component annulus and 0.35 mm plated component hole-to-copper clearance. Vias retain the global limits. All three custom checks were triggered individually by raising their thresholds on a disposable test copy.

## Repeat the checks

Run these commands from each project directory with the shared library in place. Check the reports for warnings as well as errors.

```sh
kicad-cli sch erc --exit-code-violations -o /tmp/breakout-erc.rpt *.kicad_sch
kicad-cli pcb drc --refill-zones --schematic-parity --exit-code-violations -o /tmp/breakout-drc.rpt *.kicad_pcb
```

Inspect the plotted artwork separately. KiCad’s text checks do not cover graphic line widths. The updated T-HaLow J1 matches the [2199230 drawing](../datasheets/C590859-2199230-3/2199230-B3.pdf) and supplier pad positions. The 1.60 mm right hole supersedes the original 1.80 mm hole on this carrier only. Review [hole tolerances, physical fit and tooling](assembly.md) before ordering.
