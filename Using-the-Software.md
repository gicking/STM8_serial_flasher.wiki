_STM8_serial_flasher_ is a commandline tool without graphical interface (yet). The application is called from the command line or via shell script using the following syntax:

`STM8_serial_flasher [-h] [-p port] [-b rate] [-u mode] [-f file] [-r ch] [-x] [-j] [-Q] [-q] [-v]`

    -h        print this help
    -p port   name of communication port (default: list all ports and query)
    -b rate   communication baudrate in Baud (default: 230400)
    -u mode   UART mode: 0=duplex, 1=1-wire reply, 2=2-wire reply (default: duplex)
    -f file   name of s19 or intel-hex file to flash (default: none)
    -r ch     reset STM8: 1=DTR line (RS232), 2=send 'Re5eT!' @ 115.2kBaud, 3=GPIO18 pin (Raspi) (default: no reset)
    -x        don't enable ROM bootloader after upload (default: enable)
    -j        don't jump to flash after upload (default: jump to flash)
    -Q        don't prompt for <return> prior to upload (default: prompt)
    -q        prompt for <return> prior to exit (default: no prompt)
    -v        verbose output

*Examples:* 

- Raspberry Pi and STM8 Discovery Board via UART pins and automatic reset via GPIO18 (see [hardware setup](https://github.com/gicking/STM8_serial_flasher/wiki/Hardware-Setup)):

  -`STM8_serial_flasher -p /dev/ttyAMA0 -b 57600 -u 2 -f main.hex -r 3 -q -Q`

- Raspberry Pi or Linux workstation and STM8 `muBoard` via USB and manual reset:

  -`STM8_serial_flasher -p /dev/ttyUSB0 -f main.hex -q`

- Raspberry Pi or Linux workstation and STM8 `muBoard` via USB and reset via command:

  -`STM8_serial_flasher -p /dev/ttyUSB0 -f main.hex -r 2 -q -Q`

- Windows and STM8 `muBoard` via USB and reset via DTR:

  -`STM8_serial_flasher.exe -p COM10 -f main.hex -q -Q -r 1`


*Notes:*

- Windows commandline ('cmd') requires a path on a mounted drive, i.e. path to the tool has to start with 'C:\', 'D:\' or similar. So either copy the tool to a mounted drive or use 'connect network drive' to assign a drive letter. This limitation does not apply to POSIX operating systems

- access to a serial port may be prohibited under Linux. To grant access rights see [here](https://bugs.launchpad.net/ubuntu/+source/gtkterm/+bug/949597)

- access to GPIO pins under Raspbian by default requires sudo access permissions. Until someone shows me a more elegant way, I use the simple "echo" method described [here](http://unix.stackexchange.com/questions/118716/unable-to-write-to-a-gpio-pin-despite-file-permissions-on-sys-class-gpio-gpio18)