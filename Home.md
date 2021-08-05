Welcome to the wizio-cc wiki ( the WIKI will be updated later, now is basic "help" )

# Install from "zero"
* Install VSCode
* [Install PlatfromIO](https://platformio.org/install) ( and [git](https://git-scm.com/downloads) )
* Install this platform:
* * PlatformIO Home > Platforms > Advanced Installation
* * paste https://github.com/Wiz-IO/wizio-cc
* * INSTALL

NOTE: The platform is installed from here ( GIT ), so, If I make changes, you need [re-install platform](https://github.com/Wiz-IO/wizio-cc#uninstall--fast---re-install--do-this-and-install-again-) with news

# Create Project
SDK or Arduino - **New Project**

PlatformIO -> Home -> New

* Enter Project Name
* Board search 'CC2652' boards
* Select SDK or Arduino ( is not ready yet, soon...)
* CREATE
* now, Click BUILD and you will have basic project ( from template )

# Upload / Debug
The platform will support J-LINK + OpenOCD - soon... ( need to change SEGGER driver )

**For now - Open SEGGER J-FLASH, load HEX, clear, update, run**
[youtube demo](https://www.youtube.com/watch?v=GS83TT35M40)
