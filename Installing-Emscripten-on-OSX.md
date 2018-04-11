1. Download and extract [emsdk-portable.tar.gz](https://s3.amazonaws.com/mozilla-games/emscripten/releases/emsdk-portable.tar.gz)

1. Install SDK version 1.35

   ```
   cd /???/emsdk-portable
   ./emsdk update
   ./emsdk install sdk-1.35.0-64bit
   ./emsdk activate sdk-1.35.0-64bit
   source ./emsdk_env.sh
   ```

1. If python2 is not found, try:

   ```
   ln -sf /usr/bin/python2.7 /usr/local/bin/python2
   ```

1. To be done each time a Terminal is started:

   ```
   export EMSCRIPTEN_PATH=/???/emsdk-portable/emscripten/1.35.0
   ```

1. In order to test Emscripten, and to install zlib port:

   ```
   cd $EMSCRIPTEN_PATH
   emcc tests/hello_world.cpp -s USE_ZLIB=1
   ```

1. A small correction to be made:

   ```
   ln -sf $EMSCRIPTEN_PATH/system/lib/libcxxabi/include/cxxabi.h $EMSCRIPTEN_PATH/system/local/include
   ```