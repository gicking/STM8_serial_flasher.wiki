# Welcome to the "STM8 serial flasher" wiki!

This tool allows to upload hexfiles to the STM8 microcontroller via USB using the built-in ROM bootloader (BSL). It provides a similar functionality as the "Flash Loader Demonstrator" by STMicroelectronics (STM), but should support all Windows and Posix operating systems (see [supported platforms](https://github.com/gicking/STM8_serial_flasher/wiki/Supported-Platforms)).

Notes:
- for the popular [STM8 Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1532/PF247087?sc=stm8s-discovery#) an additional UART->USB adapter is required (e.g. see UM232R by [Farnell](http://www.farnell.com)), since the board connects to the PC via SWIM (=debug interface) only
- the STM8 BSL has to be enabled after reset. This is the case for a virgin device, and is also done by the "STM8 serial flasher" after upload. For an already programmed device the BSL can be enabled via SWIM interface and "ST Visual Programmer“ tool by [STM](http://www.st.com) (Windows only)
- in principle the STM32 uses a very similar communication protocol, so adapting the flasher tool for STM32 as well should be straightforward. However, I have no board available, but please feel free to go ahead...
