**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.12.6 or Raspberry Pi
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
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Raspberry-Pi-4)

**Starting point**

1. To be done each time Terminal is started:

   ```
   cd chronotext-cross
   source setup.sh
   ```

1. In order to run a sketch (e.g. for OSX) from Terminal:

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
 
***

**Requirement for iOS**

To be done once, in Terminal:
   ```
   export IOS_DEV_TEAM=??????????
   ```
The 10 characters identifier corresponds to your own [iOS Team ID](https://developer.apple.com/account/#/membership).