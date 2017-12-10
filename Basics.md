**Prerequisites (alternative versions may work)**
- Development environment:
  - OSX 10.12.6
  - [CMake 3.10](http://www.cmake.org)
  - [Ninja 1.8.2](https://ninja-build.org)

**Starting point**

1. To be done once, in Terminal:

   ```
   cd chronotext-cross
   source setup.sh
   ```

1. In order to run a sketch (e.g. for OSX) from Terminal:

   ```
   cd $CROSS_PATH/tests/TestingLighting
   RUN_TEST -DPLATFORM=osx
   ```