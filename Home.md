# Custom Marlin firmware for Anycubic Mega Zero


## PlatformIO build environments

Environment | Board | Heated bed | Bed Leveling | Slim menus | Comments
----------- | ----- | ---------- | ------------ | ---------- | --------
anycubic_mega_zero_mbl | Anycubic | N/A | Manual Mesh Bed Leveling | slim | Highly recommended configuration for stock board 
anycubic_mega_zero | Anycubic | N/A | None | slim | Simple menus, minimal base configuration
anycubic_mega_zero_bl_zmin | Anycubic | N/A | Automatic, BLTouch: PIN27 (Servo) and Z min stop | slim |
anycubic_mega_zero_bl_a2 | Anycubic | N/A | Automatic, BLTouch: PIN27 (Servo) and EXT-A2 | slim |
anycubic_mega_zero_btt | BTT SKR mini E3 or MZ | No | Manual Mesh Bed Leveling | full |
anycubic_mega_zero_btt_bl | BTT SKR mini E3 or MZ  | No | Automatic, BLTouch: PROBE port | full |
anycubic_mega_zero_btt_bl_zmin | BTT SKR mini E3 or MZ  | No | Automatic, BLTouch: PROBE port and Z min stop | full |
anycubic_mega_zero_btt_bed | BTT SKR mini E3 or MZ | Yes | Manual Mesh Med Leveling | full |
anycubic_mega_zero_btt_bed_bl | BTT SKR mini E3 or MZ  | Yes | Automatic, BLTouch: PROBE port | full |
anycubic_mega_zero_btt_bed_bl_zmin | BTT SKR mini E3 or MZ  | Yes | Automatic, BLTouch: PROBE port and Z min stop | full |



