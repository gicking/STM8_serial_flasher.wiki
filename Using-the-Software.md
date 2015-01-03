call this program from the command line using the following syntax. For details on The "STM8 serial flasher" is a commandline tool without GUI (yet). If you feel inclined to develop a GUI, please go ahead! 

The usage is as follows:

`STM8_serial_flasher [-h] [-p COMx] [-b BR] [-r] [-f hexfile] [-j] [-q]`    

    -h    print this help
    -p    name of communication port (default: list all ports and query)
    -b    communication baudrate in Baud (default: 115200)
    -r    use LIN reply mode (default: off)
    -f    name of hexfile to flash (default: none)
    -x    don't enable ROM bootloader after upload (default: enable)
    -j    don't jump to flash after upload (default: jump to flash)
    -q    don't prompt for <return> prior to exit (default: prompt)

Notes: 
* Windows commandline ('cmd') requires a path on a mounted drive, i.e. path to the tool has to start with 'C:\', 'D:\' or similar. So either copy the tool to a mounted drive or use 'connect network drive' to assign a drive letter. This limitation does not apply to POSIX operating systems
* access to the comm-port can be prohibited under Linux. To grant access rights see [here](https://bugs.launchpad.net/ubuntu/+source/gtkterm/+bug/949597)
* script execution via double clicks may be disabled under Linux. For enabling see [here](https://www.youtube.com/watch?v=Hf5xDsiJdmw)