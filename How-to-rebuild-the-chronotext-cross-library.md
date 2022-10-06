`cd $CROSS_PATH/core/src`

Build for the relevant platform:

```
./build.osx.debug.sh
./build.osx.release.sh
./build.ios.sh
./build.android.sh
./build.android64.sh
./build.emscripten.sh
./build.mxe.sh
./build.rpi.sh
./build.rpi64.sh
./build.linux.sh
```

The resulting files will be written into the 'tree' submodule folder.

Note that all the libs are built in `release` mode, except on macOS where you have an additional `debug` mode (to be used when developing with CLION.)