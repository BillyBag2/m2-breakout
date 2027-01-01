# Breakout connector footprints

Both projects load [Breakout.pretty](Breakout.pretty/) through their project footprint tables. Keep this directory alongside the project directories. The five original footprints are adapted from the KiCad community's [official footprint library](https://gitlab.com/kicad/libraries/kicad-footprints), installed with KiCad 10.

* The TE B-key socket comes from `Connector_PCBEdge`.
* The vertical 4, 29, 33 and 34 position strips come from `Connector_PinHeader_2.54mm`.

The only change to each of those five source footprints is the front legend line width, increased from 0.12 to 0.15 mm. Pad, drill, courtyard and 3D model definitions retain the original geometry. Recheck both boards after updating the library.

T-HaLow J1 uses a sixth footprint derived from the B-key socket for TE 2199230-5. It uses a 1.60 mm positive-X locating hole and a repository-local STEP model. Keep the project and libraries directories together. See [geometry, attribution and model offsets](../docs/datasheets/M2-sockets.md).

The KiCad footprint files retain the [KiCad library licence](LICENSE.md), CC BY-SA 4.0 with the KiCad exception.

## T-HaLow UART

The six `UART_` footprints derive from KiCad 10 Connector_USB, Package_SO, Package_TO_SOT_SMD, Capacitor_SMD, Resistor_SMD and Jumper. Front legend lines use 0.15 mm strokes. JP2 and JP3 each have a continuous mask opening across a 0.30 mm copper gap and no paste. J6 reuses the J4 header footprint, rotated 180°. JP4 uses the KiCad 1×02 vertical 2.54 mm pin header with 0.15 mm legend strokes. It is excluded from assembly.

J5 uses the [HRO drawing and model](../docs/datasheets/C165948-TYPE-C-31-M-12/). The local variant adjusts the pad row, shield lands, slots, rear courtyard and legend for the drawing and board rules. The 0.65 mm holes accommodate the nominal 0.60 mm locating features. The STEP model has a 180° Z rotation and −1.05 mm Y offset. Keep the shared library beside the project.
