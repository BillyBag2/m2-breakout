# JLCPCB manufacturing notes

Reviewed 1 January 2027 for [the T-HaLow breakout](../../kicad_t-halow/) and [the generic B-key breakout](../../kicad_project/). Dimensions are in millimetres. The generic carrier uses two layers. T-HaLow revision C uses a [four-layer stack](fabrication.md#t-halow-four-layer-stack). Both target nominal 1.6 mm FR-4, green mask and white legend.

**Both designs now meet the checked legend dimensions.** The [board audit](audit.md) records the fixes and current KiCad constraints. Before ordering, confirm the J1 locating hole, module support and supplier tooling placement in the [assembly checklist](assembly.md).

* [Fabrication rules](fabrication.md) separates JLCPCB capabilities from suggested KiCad settings.
* [Assembly and order checklist](assembly.md) covers the T-HaLow connectors, tooling holes, file alignment and order checks.
* [Board audit](audit.md) records the measured geometry and how to repeat the checks.
* [Silkscreen findings](silkscreen.csv) lists each corrected text object once with its layer, position and dimensions. Coordinates use the KiCad editor origin.

The manufacturer links in each guide are the primary references. Check them again if changing copper weight, board thickness, mask colour, panel format or assembly service.
