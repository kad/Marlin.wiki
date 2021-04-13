# Wiring your sensors

## BLTouch (and clones)

### General information

BLTouch usually have 5 wires connection. 3 pin and 2 pin. Wire colors might differ, so re-check color meanings on your BLTouch documentation before connecting to board.

- 3 pin connector
  - Brown -- ground
  - Red -- Vcc or 5V, power for servo
  - Yellow -- Servo controlling signal
- 2 pin connector
  - Black -- ground
  - White -- sensor signal

### Melzi (stock board)

Stock Melzi clone board has available extension port EXT-A2, thus enables few connection options for BLTouch:

1. PIN27 for servo + EXT-A2 for sensor

   Requires [PIN27 adapter board](https://s.click.aliexpress.com/e/_9jikzt)

   Wiring example:

   ![pin27+a2](images/melzi-bltouch-pin27-a2.jpeg)

1. PIN27 for servo + Zmin for sernsor

   Requires [PIN27 adapter board](https://s.click.aliexpress.com/e/_9jikzt)

   Wiring example ![pin27+zmin](images/melzi-bltouch-pin27-zmin.jpeg)

1. EXT-A2 for servo + Zmin for sensor

   Wiring example:

   ![a2+zmin](images/melz-bltouch-a2-zmin.jpeg)

To use PIN27 (beeper pin) for controlling servo, you will need to buy PIN27 adapter board. There are several ones available on Amazon or AliExpress. I'm using [this one](https://s.click.aliexpress.com/e/_9jikzt)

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
