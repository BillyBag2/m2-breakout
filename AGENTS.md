# Working on the M.2 breakout boards

* `kicad_project/` contains the generic B-key breakout. `kicad_t-halow/` targets the LilyGO T-HaLow P4 V0.2. Keep changes scoped to the requested board.
* Use KiCad 10 and the project-local symbol libraries. Check the T-HaLow pinout against P5 and the ESP32-P4 sheet in the [module schematic](docs/datasheets/T-HaLow_P4/images/T-Halow-P4%20V0.2.PDF).
* Describe left and right from the component side with the title at the top. Keep J1 and H1 on the same module centreline. Check header and silkscreen clearance against the installed 22 mm wide module.
* On the T-HaLow board, J2 and J3 are aligned 29-pin headers. J4 carries the separate power rails and ground. Keep the pin numbers, signal names and GPIO labels on the component side.
* After layout edits, refill zones and run KiCad ERC and PCB DRC with schematic parity. Inspect the preview and check that the pinout still matches the pads.
* Keep manufacturing files consistent with the design. Follow the [JLCPCB export notes](kicad_t-halow/jlcpcb/README.md), including header centroid corrections, and compare the CPL against the exported paste and drill coordinates.
* Use asterisks for Markdown lists. Keep component datasheets under `docs/datasheets/<LCSC>-<MPN>/` with a short README.
