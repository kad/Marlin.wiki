# Custom Marlin firmware for Anycubic Mega Zero series

## Compatible printers

  - Anycubic Mega Zero
  - Anycubic Mega Zero V2.0 -- Only in Marlin bugfix-2.0.x branch now. Not compatible with 2.0.7.2.

## Supported Hardware
  - Stock Anycubic Mega Zero motherboard (Melzi clone, ATmega1284p based)
  - BigTreeTech SKR mini MZ V1.0
  - BigTreeTech SKR mini E3 V2.0

## Supported features
  - Manual and automatic bed leveling
  - Simple and Smart Filament sensors
  - Only in SKR nano build variants:
    - BTT UPS module
    - BTT Relay Module v1.2

  Note: see [build variants](Build-Variants) for details

## Installing firmware

### Stock motherboard, requires USB connection for flashing new firmware
  - Most recommended way: [Build and install from sources](Flashing-from-source)
  - Simplest way: [use OctoPrint Firwmare Update plugin](Flashing%3A-OctoPrint) if you are using OctoPrint.
  - Flashing binary firmware:
    - [Linux](Flashing%3A-Linux)
    - [MacOS X](Flashing%3A-MacOS)
    - [Windows](Flashing%3A-Windows)

### BTT SKR mini MZ and BTT SKR mini E3 V2.0 boards, via microSD card

  - Pre-built Binary
    - Download to microSD card from release page according to your needed feature set.
      - Example: `anycubic_mega_zero_btt_bed_bl_zmin-firmware.bin`
  - Build from source
    - Compiled binary located in `.pio/build/anycubic_mega_zero_btt_xxx/anycubic_mega_zero_btt_xxx-firmware.bin`
  - Copy firmware file to microSD card
  - Rename file on microSD card to `firmware.bin`
  - Power cycle your printer with microSD card inserted
  - Firmware will be updated and printer will reboot