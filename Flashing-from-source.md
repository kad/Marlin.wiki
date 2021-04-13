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

## VS Code + PlatformIO
 - Check official [Marlin documentation](https://marlinfw.org/docs/basics/install_platformio_vscode.html) for installing VSCode and PlatformIO plugin.
 - Open source directory in VSCode.
 - On the PlatformIO tab on the left, you will see list of build targets detected by PlatformIO. Select desired variant and use `Build` to build it. See below screenshot as example of usage: ![VSCode targets](images/vscode-kad-build-targets.png)
