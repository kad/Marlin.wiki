# Wiring your sensors

## BLTouch (and clones)

### Melzi (stock board)
### BTT SKR mini MZ/E3
### BTT SKR E3 Turbo

## BFPTouch

  - [BFPTouch - Poor's man BLtouch](https://www.thingiverse.com/thing:2890290) - a simple DIY BLTouch alternative. Requires few printed parts, micro servo and cheap optical endstop switch.
  - Wiring is similar to BLTouch, with few differences:
    - Pull-up is not enabled for optical endstop, thus check if your endstop has 3 wires and will require Vcc connected as well 
    - Configure servo angles based on your setup using [Marlin M281 G-code](https://marlinfw.org/docs/gcode/M281.html)

## Inductive Sensors (PINDA v2)

  - TODO

## Allen Key Probe

  - [Anycubic Mega Zero Allen Key Probe](https://www.thingiverse.com/thing:4574066)
  - [Ken Sanislo](https://www.thingiverse.com/ksanislo)
    - [Details with example of wiring](https://www.thingiverse.com/make:916775)
    - [Demo](https://www.youtube.com/watch?v=Bhk3W916WUE)

# Calibration and usage
