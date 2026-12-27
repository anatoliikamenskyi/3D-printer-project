# Firmware

The latest firmware flashed onto the printer's control board.

- **Firmware:** [Marlin](https://github.com/MarlinFirmware/Marlin) 2.1
- **Board:** Makerbase MKS Robin Nano V1.2
- **Drivers:** MKS-TMC2225 V1.0

## My changes
- Bed and build height: [X × Y × Z mm]
- Motor directions
- Motor speeds and accelerations
- Endstops
- Bl touch bed leveling and z endstop
- Other smaller changes, which optimize the printer

## Flashing
1. Build the firmware in VsCode with extensions PlatformIO IDE and Auto Build Marlin.
2. Copy Robin_nano35.bin from folder .pio/build/mks_robin_nano_v1v2/ to an SD card.
3. Insert the card into the board and power it on.
4. The board should flush in around 30 seconds. If it had flashed contents of the sd card will change

**Note:** The board only flashed once the file had the expected name, Robin_nano43.bin. However, it can also sometimes require just Robin_nano35.bin