**Prerequisites**
- Development environment:
  - macOS, Raspberry Pi or Linux
  - CMake
  - Ninja
- macOS and iOS platforms:
  - XCode
  - Command line tools
- iOS platform:
  - [ios-deploy](https://github.com/phonegap/ios-deploy)
- Browser (emscripten):
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/Installing-Emscripten-on-macOS)
- Android:
  - Android Studio
- Windows (mxe):
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/Installing-MXE-on-macOS)
- Raspberry Pi:
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Raspberry-Pi-4-(Buster-32bit))
- Linux:
  - [Instructions](https://github.com/arielm/chronotext-cross/wiki/How-to-setup-Linux-(Ubuntu-64bit))

**Starting point**

1. Follow the instructions in [Hello, world](https://arielm.github.io/cross-blog/2022/10/06/hello-world.html) and [Running in the browser](https://arielm.github.io/cross-blog/2022/10/06/running-in-the-browser.html) from the blog.

1. In order to run a sketch (e.g. TestingLighting for macOS) from Terminal:

   ```
   cd $CROSS_PATH/tests/TestingLighting
   RUN_TEST -DPLATFORM=osx
   ```
   The resulting executable will be in `build/osx`.

1. Platform shortcuts:
   - osx
   - mxe
   - ios
   - android
   - android64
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