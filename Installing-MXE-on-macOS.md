[MXE](https://mxe.cc) is a toolchain for building windows executables. In the past, it was also possible to use [Wine](https://www.winehq.org) for running the windows executables, but it's not compatible anymore with the recent versions of macOS.

1. Get the MXE repo
   ```
   git clone https://github.com/mxe/mxe.git
   cd mxe
   ```

1. Build the required components
   ```
    make cc
    make cmake
    make -B ccache MXE_USE_CCACHE= && make expat
    make boost
   ```

1. To be done each time a Terminal is started:
   ```
   export MXE_PATH=path/to/mxe
   export PATH=$PATH:path/to/mxe/usr/bin
   ```
