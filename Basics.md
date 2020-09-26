**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.12.6, Raspberry Pi or Linux
  - [CMake 3.10](http://www.cmake.org)
  - [Ninja 1.8.2](https://ninja-build.org)
- OSX and iOS platforms:
  - XCode 9.1
  - Command line tools
- iOS platform:
  - [ios-deploy](https://github.com/phonegap/ios-deploy)
- Emscripten:
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/Emscripten-prerequisites)
- Android and Windows/MXE:
  - Instructions TBD
- Raspberry Pi:
  - Instructions: [[1]](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Raspberry-Pi-4-(Buster-32bit)) or [[2]](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Raspberry-Pi-4-(gentoo64))
- Linux:
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Linux-(Ubuntu-64bit))

**Starting point**

1. To be done each time Terminal is started (will set the CROSS_PATH variable):

   ```
   cd chronotext-cross
   source setup.sh
   ```

1. In order to run a sketch (e.g. TestingLighting for OSX) from Terminal:

   ```
   cd $CROSS_PATH/tests/TestingLighting
   RUN_TEST -DPLATFORM=osx
   ```

1. Platform shortcuts:
   - osx
   - mxe
   - ios
   - android
   - emscripten
   - rpi
   - rpi64
   - linux
 
***

**Requirement for iOS**

To be done once, in Terminal:
   ```
   export IOS_DEV_TEAM=??????????
   ```
The 10 characters identifier corresponds to your own [iOS Team ID](https://developer.apple.com/account/#/membership).