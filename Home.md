# Welcome to the "STM8 serial flasher" wiki!

This tool allows to upload hexfiles to the STM8 microcontroller via USB using the built-in ROM bootloader (BSL). It provides a similar functionality as the "Flash Loader Demonstrator" by STMicroelectronics (STM), but should support all Windows and Posix operating systems (see [supported platforms](https://github.com/gicking/STM8_serial_flasher/wiki/Supported-Platforms)).

See other Wiki pages for instructions on [building](https://github.com/gicking/STM8_serial_flasher/wiki/Building-the-Software) and [using](https://github.com/gicking/STM8_serial_flasher/wiki/Using-the-Software) the software. Have fun! ![:-)](http://fun.resplace.net/Emoticons/LOLLaughingOutLoad/LOL.gif)

Notes:
- for the popular [STM8 Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1532/PF247087?sc=stm8s-discovery#) an additional UART->USB adapter is required (e.g. see UM232R by [Farnell](http://www.farnell.com)), since the board connects to the PC only via SWIM (=debug interface)
- the STM8 bootloader has to be enabled for uploading code
  - for a virgin device this is automatically the case
  - uploading code via STM8_serial_flasher activates the BSL by default (see 'usage')
  - for other devices the BSL can be enabled via the free "[ST Visual Programmer](http://www.st.com/web/en/catalog/tools/PF210568)" tool (Windows only) by STM
- the STM8 bootloader protocol is described in application note [UM0560](http://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&sqi=2&ved=0CCkQFjAB&url=http%3A%2F%2Fwww.st.com%2Fst-web-ui%2Fstatic%2Factive%2Fen%2Fresource%2Ftechnical%2Fdocument%2Fuser_manual%2FCD00201192.pdf&ei=z2OoVNOkBMWuPPH6gNgG&usg=AFQjCNHUIuiAq3XTGy9Fr6E5lZen-wqhkw&bvm=bv.82001339,d.ZWU) by STM. The STM32 uses a very similar communication protocol, so adapting the flasher tool for STM32 should be straightforward. However, I have no board available, but please feel free to go ahead...
- this software includes some RAM code by STM, which is required for flash programming. This code was copied from the freely available "[Flash Loader Demonstrator](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF257525?s_searchtype=keyword)" tool by STM. All rights to the contained RAM code remain with STM.