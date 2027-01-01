# Breakout connector footprints

Both projects load [Breakout.pretty](Breakout.pretty/) through their project footprint tables. Keep this directory alongside the project directories. The five footprints are adapted from the KiCad community's [official footprint library](https://gitlab.com/kicad/libraries/kicad-footprints), installed with KiCad 10.

* The TE B-key socket comes from `Connector_PCBEdge`.
* The vertical 4, 29, 33 and 34 position strips come from `Connector_PinHeader_2.54mm`.

The only change to each source footprint is the front legend line width, increased from 0.12 to 0.15 mm. Pad, drill, courtyard and 3D model definitions retain the original geometry. Recheck both boards after updating the library.

The library files retain the [KiCad library licence](LICENSE.md), CC BY-SA 4.0 with the KiCad exception.
