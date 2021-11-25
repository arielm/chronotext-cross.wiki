**Prerequisites (alternative versions may work)**
- Development environment:
  - macOS, Raspberry Pi or Linux
  - CMake
  - Ninja
- macOS and iOS platforms:
  - XCode
  - Command line tools
- iOS platform:
  - [ios-deploy](https://github.com/phonegap/ios-deploy)
- Emscripten:
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/Installing-Emscripten-on-OSX)
- Android and Windows (mxe):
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

1. In order to run a sketch (e.g. TestingLighting for macOS) from Terminal:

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

**Requirement for iOS (if ios-deploy is used)**

To be done once, each time Terminal is started:
   ```
   export IOS_DEV_TEAM=??????????
   ```
The 10 characters identifier corresponds to your own [iOS Team ID](https://developer.apple.com/account/#/membership).