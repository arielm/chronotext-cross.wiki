**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.10.3
  - [CMake](http://www.cmake.org)
  - [Ninja](https://ninja-build.org)

**Starting point**

1. To be done once, in Terminal:

   ```
   cd chronotext-cross
   source setup.sh
   ```

1. In order to run a sketch (e.g. for Android) from Terminal:

   ```
   cd $CROSS_PATH/tests/TestingLighting
   RUN_TEST -DPLATFORM=android
   ```