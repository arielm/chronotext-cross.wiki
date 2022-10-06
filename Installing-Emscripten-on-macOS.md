1. Get the emsk repo
   ```
   git clone https://github.com/emscripten-core/emsdk.git
   cd emsdk
   ```

1. Download and install the latest SDK tools
   ```
   ./emsdk install latest
   ```

1. Make the latest SDK active for the current user
   ```
   ./emsdk activate latest
   ```

1. To be done each time a Terminal is started:
   ```
   export EMSCRIPTEN_PATH=/path-to/emsdk/upstream/emscripten
   cd $EMSCRIPTEN_PATH
   source ../../emsdk_env.sh
   ```

1. In order to test Emscripten, and to install zlib port:

   ```
   cd $EMSCRIPTEN_PATH
   emcc tests/hello_world.cpp -s USE_ZLIB=1
   ```
