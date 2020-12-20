# Note
Starting from [release v2.0.7.2-kad2-unified](https://github.com/kad/Marlin/tree/v2.0.7.2-kad2-unified) the platformio.ini contains multiple build targets that automatically customize firmware configuration based on desired set of features.

# Currently supported build variants

## Anycubic Mega Zero stock board (Melzi clone, ATmega1284p based)

### Common settings
 - Slim menus

### Build variants

Variant | Comments
------- | --------
anycubic_mega_zero | Simple menus, no advanced bed leveling
anycubic_mega_zero_mbl | **Highly recommended configuration**. Manual Mesh Bed Leveling
anycubic_mega_zero_bl_a2 | Automatic bed leveling, BLTouch is connected to PIN27 (Servo) and EXT-A2
anycubic_mega_zero_bl_zmin | Automatic bed leveling, BLTouch is connected to PIN27 (Servo) and Z min stop
anycubic_mega_zero_bl_zmin_fs | Automatic bed leveling, BLTouch is connected to PIN27 (Servo) and Z min stop. Filament sensor connected to EXT-A2
anycubic_mega_zero_bl_zmin_sfs | Automatic bed leveling, BLTouch is connected to PIN27 (Servo) and Z min stop. BigTreeTech Smart Filament Sensor connected to EXT-A2
anycubic_mega_zero_bed | Same as anycubic_mega_zero, with heated bed
anycubic_mega_zero_bed_mbl | Same as anycubic_mega_zero_mbl, with heated bed
anycubic_mega_zero_bed_bl_a2 | Same as anycubic_mega_zero_bl_a2, with heated bed
anycubic_mega_zero_bed_bl_zmin | Same as anycubic_mega_zero_bl_zmin, with heated bed


## BigTreeTech SKR mini MZ 1.0 or SKR mini E3 2.0 (STM32F103RCT6 based) with Nanolib

### Common settings
 - Nano STM32 Library for reducing firmware size
 - Full set of LCD menus
 - Additional flash space allowed to enable more features:
   - Advanced pause function (including park head function)
   - Filament load/unload
   - NeoPixel support (max 16 leds)
   - Tramming assist
   - PID tuning menus
   - Power failure Detect with BTT UPS module
   - Controlling state of PSU with BTT Relay Module V1.2
   - BTT Smart Filament Sensor supported (disabled by default)


### Build variants

Variant | Comments
------- | --------
anycubic_mega_zero_btt_nano              | Manual Mesh Bed Leveling
anycubic_mega_zero_btt_nano_bl           | Automatic bed leveling, BLTouch is connected to PROBE port
anycubic_mega_zero_btt_nano_bl_zmin      | Automatic bed leveling, BLTouch is connected to PROBE port and Z min stop
anycubic_mega_zero_btt_nano_bl_e0fan     | Same as anycubic_mega_zero_btt_nano_bl, but FAN1 is automatic extruder fan
anycubic_mega_zero_btt_nano_bed          | Heated Bed, Manual Mesh Med Leveling
anycubic_mega_zero_btt_nano_bed_bl       | Heated Bed, Automatic bed leveling, BLTouch is connected to PROBE port
anycubic_mega_zero_btt_nano_bed_bl_zmin  | Heated Bed, Automatic bed leveling, BLTouch is connected to PROBE port and Z min stop


## BigTreeTech SKR mini MZ 1.0 or SKR mini E3 2.0 (STM32F103RCT6 based)

### Common settings
 - Standard STM32 Library does not allow to enable many features due to flash size constrains.
 - Full set of LCD menus

### Build variants

Variant | Comments
------- | --------
anycubic_mega_zero_btt                  |   SKR mini E3/MZ, Manual Mesh Bed Leveling
anycubic_mega_zero_btt_bl               |   SKR mini E3/MZ, Automatic bed leveling, BLTouch is connected to PROBE port
anycubic_mega_zero_btt_bl_zmin          |   SKR mini E3/MZ, Automatic bed leveling, BLTouch is connected to PROBE port and Z min stop
anycubic_mega_zero_btt_bed              |   SKR mini E3/MZ, Heated Bed, Manual Mesh Med Leveling
anycubic_mega_zero_btt_bed_bl           |   SKR mini E3/MZ, Heated Bed, Automatic bed leveling, BLTouch is connected to PROBE port
anycubic_mega_zero_btt_bed_bl_zmin      |   SKR mini E3/MZ, Heated Bed, Automatic bed leveling, BLTouch is connected to PROBE port and Z min stop

