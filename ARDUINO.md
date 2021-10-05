# Create Arduino Project

PlatformIO -> Home -> New

* Enter Project Name
* Board search 'CC2652' boards
* Select Arduino
* CREATE

# INI
```ini
[env:CC2652]
platform = wizio-cc
board = CC2652
framework = arduino

monitor_port = COM34
monitor_speed = 115200
build_flags = 
    ;-D FLAG
    ;-L $PROJECT_DIR/lib/
    ;-l libSome

;board_build.freertos = enable ; FreeRTOS support
```

# Upload / Debug
The platform will support J-LINK + OpenOCD - soon...

**For now - Open SEGGER J-FLASH, load HEX, clear, update, run**

NOTE: Upload temporarily solution
* [ on Windows ] copy JLinkARM.dll to C:/Windows ... click [ PIO Upload ]
* [ on Linux   ] https://github.com/square/pylink#on-linux [ PIO Upload ]
* [ on Mac     ] https://github.com/square/pylink#on-mac [ PIO Upload ]


[youtube demo](https://www.youtube.com/watch?v=GS83TT35M40)

# NOTES & TODO
Arduino memory use custom heap, source code form FreeRTOS [heap_4.c](https://github.com/Wiz-IO/framework-wizio-cc/blob/main/arduino/cores/CC2652/arduino_heap_4.c), The heap size is rest of RAM

Basic support [GPIO, UART](https://github.com/Wiz-IO/examples-wizio-cc/blob/main/arduino/hello-world/src/main.cpp), SPI, I2C

RF - I currently have very little information on HOW it works. [Here is basic code for experiments](https://github.com/Wiz-IO/framework-wizio-cc/tree/main/arduino/libraries/CC2652/RF)
