 - Install USB-Serial drivers for your printer, if needed.
   - [CH340 Windows vendor driver available from here](http://www.wch-ic.com/downloads/CH341SER_EXE.html)
 - Install avrdude: https://download.savannah.gnu.org/releases/avrdude/avrdude-6.3-mingw32.zip
   - If you don't understand how to install it, watch [this video, 2 min](https://www.youtube.com/watch?v=B7KQ3W4RxcA) or [this video for older Windows](https://m.youtube.com/watch?v=KZOhKWr0PdE)
   - You may need to install also [libsub-win32](https://sourceforge.net/p/libusb-win32/wiki/Home/)
 - Using avrdude:
    ```
    avrdude -v -p atmega1284p -c arduino -b 115200 -D -P COMx -U flash:w:Anycubic-Mega-Zero-firmware.hex:i
    ```
    Notes: 
      - Replace `COMx` with your actual COM port where printer is attached
      - Replace `Anycubic-Mega-Zero-firmware.hex` if you have different firmware filename

- Alternatively to use command line avrdude utility, you can use [GUI wrapper for it - AVRDUDESS](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/)
![avrdudess screenshot](images/avrdudess-screenshot.png)
TODO: Add screenshots/example of using [avrdudess](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/)