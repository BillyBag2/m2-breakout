# M.2 B-Key Breakout Board

## Project Overview

The aim of this project is to develop an M.2 B-Key breakout board that provides convenient access to the electrical interfaces of compatible M.2 modules for prototyping, testing, development and integration into custom electronic systems.

### T-HaLow P4 Module

The first candidate is a Lilygo T-HaLow P4 module.
A M.2 2280 form factor module with a B-Key edge connector, it provides a range of interfaces.

* [Carrier schematic (PDF)](kicad_t-halow/schematic.pdf)
* [Board preview](kicad_t-halow/preview.png) and [3D assembly preview](kicad_t-halow/assembly.png)
* [LilygoT-HaLow P4](https://lilygo.cc/products/t-halow-p4)
* [Xinyuan-LilyGO/T-Halow-P4](https://github.com/Xinyuan-LilyGO/T-Halow-P4)
* [T-HaLow P4 Wiki](https://wiki.lilygo.cc/products/t-halow-series/t-halow-p4/)
* [Native USB ports, GPIO links and power selection](kicad_t-halow/USB.md)
* [Onboard USB-C UART wiring and power link](docs/datasheets/T-HaLow_P4/README.md#carrier-usb-c-uart)
* [Module schematic and ESP32-C6 programming notes](docs/datasheets/T-HaLow_P4/README.md)

![T-HaLow P4](./docs/datasheets/T-HaLow_P4/images/8b70940d50dff0b30ca593a2c67125cd.avif)

![M.2 B-Key Connector](./docs/datasheets/T-HaLow_P4/images/m.2.png)

> [!WARNING]
> This is NOT a standard M.2 module, but it is compatible with the M.2 B-Key interface and can be used for prototyping and development purposes.

## Objectives

* Provide accessible connections to M.2 B-Key module interfaces.
* Support module evaluation, testing and hardware development.
* Ensure electrical and mechanical compatibility with the intended modules.
* Produce a reliable, cost-effective and manufacturable PCB.
* Ensure compatibility with JLCPCB manufacturing and assembly services.
* Evaluate the accuracy, reliability and efficiency of AI-assisted PCB development.
* Establish a repeatable foundation for future electronic hardware projects.

## Expected Deliverables

* Complete electronic schematic.
* Production-ready PCB layout.
* Bill of Materials (BOM).
* PCB manufacturing and assembly files.
* Technical documentation and connector pinouts.
* Electrical and mechanical validation records.
* Assembled and tested prototype.

## Success Criteria

The project will be considered successful when a fully functional M.2 B-Key breakout board has been designed, manufactured, assembled and tested, with all intended interfaces operating correctly and the design documented sufficiently for reproduction and future development.