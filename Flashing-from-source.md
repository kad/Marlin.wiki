## PlatformIO CLI
 - Install [PlatformIO Core CLI](https://docs.platformio.org/en/latest/core/index.html)
 - Download and unpack to some directory [release source archive](https://github.com/kad/Marlin/releases)
 - To compile binary firmware file from source:
   ```
   pio run -e anycubic_mega_zero_melzi
   ```
 - To flash compiled binary to the printer (only for stock motherboard): 
   ```
   pio run -e anycubic_mega_zero_melzi_ -t upload
   ``` 
  
   Notes: 
    - Replace `anycubic_mega_zero_melzi` with desired [build variant](Build-Variants)
    - It is also possible [to use VSCode PlatformIO extensions](Using-VSCode) for build and upload firmware.
