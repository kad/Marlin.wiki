
Source installation:
  - Install [PlatformIO Core CLI](https://docs.platformio.org/en/latest/core/index.html)
  - Download and unpack to some directory release source archive
  - To compile: `pio run`
  - To flash: `pio run -t upload` 

Warning about binary files:
  - use at your own risk
  - read manuals for tools that you're going to use (avrdude, ...)
  - It is always safe way to build / flash from sources.

Using binary file
  - OctoPrint Firmware Updater plugin
    - Homepage and documentation: https://plugins.octoprint.org/plugins/firmwareupdater/
    - Settings:
      - Flash method: avrdude
      - AVR MCU: ATmega1284p
      - AVR Programmer Type: arduino
      - Advanced settings: avrdude Baud Rate: 115200
    - Then select your serial port, select firmware file and click "Flash from file"

  - On Linux
    - Install avrdude in your Linux distribution. 
       - Debian/Ubuntu: `apt install avrdude`
       - Fedora/CentOS: `dnf install avrdude` or `yum install avrdude`
       - OpenSUSE: `zypper in avrdude`   
    - Using avrdude:
    ```
    avrdude -v -p atmega1284p -c arduino -b 115200 -D -P /dev/ttyUSB0 -U flash:w:Anycubic-Mega-Zero-firmware.hex:i
    ```
  - On MacOS
    - Install USB-Serial drivers for your printer, if needed.
       - [CH340 MacOS X vendor driver available from here](http://www.wch-ic.com/downloads/CH341SER_MAC_ZIP.html)
    - Install avrdude: `brew install avrdude`
    - Using avrdude:
    ```
    avrdude -v -p atmega1284p -c arduino -b 115200 -D -P /dev/cu.usbserial -U flash:w:Anycubic-Mega-Zero-firmware.hex:i
    ```

  - On Windows, completely untested
    - Install USB-Serial drivers for your printer, if needed.
       - [CH340 Windows vendor driver available from here](http://www.wch-ic.com/downloads/CH341SER_EXE.html)
    - Install avrdude: https://download.savannah.gnu.org/releases/avrdude/avrdude-6.3-mingw32.zip
    - Using avrdude: refer to above commands for Linux/MacOS. Windows binary should behave the same, but you need to update -P argument, to point to your COMx port number.