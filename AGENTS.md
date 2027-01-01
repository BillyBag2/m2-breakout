# Working on the M.2 breakout boards

* `kicad_project/` contains the generic B-key breakout. `kicad_t-halow/` targets the LilyGO T-HaLow P4 V0.2. Keep changes scoped to the requested board.
* Use KiCad 10 and the project-local symbol libraries. Check the T-HaLow pinout against P5 and the ESP32-P4 sheet in the [module schematic](docs/datasheets/T-HaLow_P4/T-Halow-P4%20V0.2.PDF).
* Describe left and right from the component side with the title at the top. Keep J1 and H1 on the same module centreline. Check header and silkscreen clearance against the installed 22 mm wide module.
* On the T-HaLow board, J2 and J3 are aligned 29-pin headers. J4 carries the separate power rails and ground. Keep the pin numbers, signal names and GPIO labels on the component side.
* After layout edits, refill zones and run KiCad ERC and PCB DRC with schematic parity. Inspect the preview and check that the pinout still matches the pads.
* Keep the T-HaLow design previews in `kicad_t-halow/`. After schematic edits, run `kicad-cli sch export pdf -o schematic.pdf t-halow.kicad_sch` from that directory and inspect the PDF for clipped or overlapping labels. After PCB edits, refresh both the front view (`preview.png`) and angled view (`assembly.png`).
* Keep manufacturing files consistent with the design. Follow the [JLCPCB export notes](kicad_t-halow/jlcpcb/README.md), including header centroid corrections, and compare the CPL against the exported paste and drill coordinates.
* Use asterisks for Markdown lists. Keep component datasheets under `docs/datasheets/<LCSC>-<MPN>/` with a short README.

## JLCPCB checks for both projects

* Follow [the fabrication guide](docs/jlcpcb/fabrication.md) for the generic two-layer board and the four-layer T-HaLow board. Include In1.Cu and In2.Cu in T-HaLow fabrication exports. Preserve the In2.Cu ground reference beneath the native USB pairs and keep the six header links normally open. Keep the project rules and matching `.kicad_dru` files together. Check any proposed exceptions against the actual board options.
* For T-HaLow USB edits, preserve the paired _P and _N labels, class assignments and 90 Ω profile. Keep the .kicad_dru limits and [USB routing table](kicad_t-halow/USB.md#kicad-routing-constraints) in sync. Check the 0.20 mm width and 0.30 mm gap on long runs manually after routing. Reconfirm impedance with the fabricator if the stack or geometry changes.
* Use at least 1.00 mm legend height, 0.15 mm strokes and 0.15 mm pad-to-silk clearance. Inspect pin 1 marks, footprint outlines and plotted text after solder mask subtraction. KiCad’s text rule misses thin graphic lines.
* Use the shared [Breakout footprints](libraries/README.md) through each project’s `fp-lib-table`. Stock connector footprints can restore 0.12 mm lines. Check both boards after changing a shared footprint.
* Keep component drill spacing and plated annulus checks separate from via rules. Check the part drawing before changing locating holes. H1 and J1 holes are not assembly tooling holes.
* Check the assembled module leaves the labels and J4 accessible. Review the supplier's tooling placement before approving production. Record the state of any open fit checks in [the audit](docs/jlcpcb/audit.md).
