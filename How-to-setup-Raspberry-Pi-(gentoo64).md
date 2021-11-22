Unlike the other platforms which are cross-compiled on OSX, you must compile directly on a Raspberry Pi.

Once your Raspberry 3 or 4 is configured with [Raspberry Pi gentoo64](https://github.com/sakaki-/gentoo-on-rpi-64bit) (Desktop), install the following dependencies:

```
sudo emerge dev-util/cmake
sudo emerge dev-util/ninja
sudo emerge dev-libs/boost
sudo emerge media-libs/libpng
```

Then you're ready to clone the repository:

```
git clone --recurse-submodules https://github.com/arielm/chronotext-cross
```

Finally, to be done once on this platform: [build the chronotext-cross library](https://github.com/arielm/chronotext-cross/wiki/How-to-rebuild-the-chronotext-cross-library).