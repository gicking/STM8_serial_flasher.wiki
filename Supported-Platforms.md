Currently _STM8 serial flasher_ has only been tested for some operating systems and a few USB<->RS232 adapters. However, since only standard COM-port routines are used, it should run without changes under all Win and POSIX platforms. In any case, below please find a list of tested STM8 devices, operating systems and hardware setups. 

***

tested successfully with following operating systems:
- Windows 7 Professional SP1
- Windows Vista Home Basic SP2
- MacOS X 10.10 and 10.11
- Ubuntu 14.04 LTS
- Raspberry Pi 1+2 Model B running Raspbian "Wheezy" (both USB and UART)

***

tested successfully with following USB<->RS232 adapter chips:
- FTD232 ([FTDI](http://www.ftdichip.com))
- PL2303 ([Prolific](http://www.prolific.com.tw/US/index.aspx))
- CP2101 ([Silicon Labs](http://www.silabs.com))

Please add to the above lists if you can verify new setups - else please drop me a note with the technical details and the corresponding error message. Thanks a lot in advance! 