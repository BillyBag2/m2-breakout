# LilyGO T-HaLow P4

The [V0.2 schematic](T-Halow-P4%20V0.2.PDF) shows the connectors on sheet 2, the ESP32-P4 on sheet 3 and the ESP32-C6 on sheet 4. Verify pad locations on your module before probing. The [product photo](images/T-Halow-P4.webp) shows a different board revision.

## Updating the C6 from the P4

The P4 can send a firmware image over SDIO if the running C6 firmware supports ESP-Hosted updates and has an appropriate OTA partition layout. See Espressif’s [host-initiated update example](https://components.espressif.com/components/espressif/esp_hosted/versions/2.11.6/examples/host_performs_slave_ota?language=en). Support in the factory firmware remains unverified.

| Signal | P4 GPIO | C6 pin |
| --- | --- | --- |
| SD2_D0 | 14 | GPIO20 |
| SD2_D1 | 15 | GPIO21 |
| SD2_D2 | 16 | GPIO22 |
| SD2_D3 | 17 | GPIO23 |
| SD2_CLK | 18 | GPIO19 |
| SD2_CMD | 19 | GPIO18 |
| C6_WAKEUP | 6 | GPIO2 |
| C6_RST/EN | 54 | EN |

The P4 controls C6 reset. The schematic shows no direct P4 connection to C6_BOOT or the C6 programming UART. Keep the test points and JP1 accessible for initial flashing or recovery if the C6 stops responding over SDIO.

## Carrier USB-C UART

The [carrier](../../../kicad_t-halow/preview.png) has a dedicated USB-C port J5 at the top right. It powers the [CH340C](../C84681-CH340C/) through a [3.3 V regulator](../C82942-ME6211C33M5G-N/). Its USB data and supply rails are separate from the M.2 signals. Ground is shared.

Use a straight 2.54 mm cable between J6 and the module’s JP1 pins 10–13. The two rows run in the same order. The PCB already crosses TX and RX through 1 kΩ series resistors. With the title upright, the top pin on J6 is RX.

| Carrier J6 | Module JP1 | Function |
| --- | --- | --- |
| 4 RX | 13 C6_TX | From C6 to USB |
| 3 TX | 12 C6_RX | From USB to C6 |
| 2 3V3 | 11 VDD3V3 | Optional power via JP2 |
| 1 GND (square pad) | 10 GND | Common return |

**Leave JP2 open for normal use.** Power the module separately and use a USB data cable at J5. With JP2 open, J6 pin 2 can still be live from the module through the cable. The link disconnects only the adapter supply. Avoid driving an unpowered target through the UART.

To supply a small 3.3 V load, disconnect power and bridge the two exposed pads marked `3V3 LINK` with solder. Remove the bridge with solder wick to reopen it. There is no reverse-current blocking. Never bridge two active supplies. The regulator’s available current depends on USB power and heat dissipation. Operation of the entire T-HaLow board from this link has not been verified.

The adapter has no automatic boot or reset control. For recovery, use the test points below.

## C6 serial recovery

| Access point | Signal | Connection |
| --- | --- | --- |
| TP3 | C6_BOOT | C6 GPIO9, hold low during reset |
| TP4 | C6_RST/EN | C6 EN, active low |
| JP1 pin 10 | GND | Adapter ground |
| JP1 pin 12 | C6_RX | Adapter TX |
| JP1 pin 13 | C6_TX | Adapter RX |

These UART signals are absent from the P5 M.2 edge connector. Use a 3.3 V logic USB-to-UART adapter with the module powered normally. Leave adapter power disconnected.

* Ensure P4 GPIO54 is high impedance before grounding TP4 to avoid driving against the P4.
* Hold TP3 low, pulse TP4 low, then release TP4 while keeping TP3 low. GPIO8 must be high at reset for download mode. Verify its state on the actual module.
* Release TP3 and use esptool with the ESP32-C6 target. Reset again with TP3 released for normal boot.

This recovery procedure is based on the schematic and Espressif’s [C6 boot mode guide](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/boot-mode-selection.html). It has not been tested on hardware.
