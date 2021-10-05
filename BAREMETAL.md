# Create SDK Project 

SDK is only HAL layer - **driverlib**

PlatformIO -> Home -> New

* Enter Project Name
* Board search 'CC2652' boards
* Select SDK
* CREATE

# INI
```ini
[env:CC2652]
platform = wizio-cc
board = CC2652
framework = baremetal

monitor_port = COM34
monitor_speed = 115200

;board_build.linker = $PROJECT_DIR/custom.ld ; change default SDK linker script

build_flags = ; look PlatformIO documentation
    ;-D some_key
    ;-l some_lib
    ;-L ... etc
```

# Upload / Debug
The platform will support J-LINK + OpenOCD - soon...

NOTE: Upload temporarily solution
* [ on Windows ] copy JLinkARM.dll to C:/Windows ... click [ PIO Upload ]
* [ on Linux   ] https://github.com/square/pylink#on-linux [ PIO Upload ]
* [ on Mac     ] https://github.com/square/pylink#on-mac [ PIO Upload ]

**For now - Open SEGGER J-FLASH, load HEX, clear, update, run**
[youtube demo](https://www.youtube.com/watch?v=GS83TT35M40)