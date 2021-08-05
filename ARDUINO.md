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
```