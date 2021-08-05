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
framework = sdk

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

**For now - Open SEGGER J-FLASH, load HEX, clear, update, run**
[youtube demo](https://www.youtube.com/watch?v=GS83TT35M40)