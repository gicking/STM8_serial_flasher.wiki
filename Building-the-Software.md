The "STM8 serial flasher" tool is written in ANSI-C with some additional routines required for serial communication. However all required libs are part of all standard compiler suites and shouldn't pose a compatibility issue. In case of portability issues please contact the author for support.

***

### Windows
use any of the below options for building the tool:
* open file "STM_BSL_flasher.dev" with [DevC++](http://sourceforge.net/projects/orwelldevcpp/) and press "build all"
* double-click '_compile.bat'. Requires gcc and mingw32-make to be installed and in PATH. May require some modifications to the batchfile and makefile

***

### MacOSX
use any of the below options for building the tool:
* open terminal and change to the project directory. Then type "make"
* double-click '_compile.command' in Finder window. Requires gcc and make to be installed and in PATH. May require some modifications to the batchfile and makefile

***

### Linux
use any of the below options for building the tool:
* open terminal and change to the project directory. Then type "make"
* double-click '_compile.sh' in Finder window. Requires gcc and make to be installed and in PATH. May require some modifications to the batchfile and makefile
