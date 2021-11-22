Unlike the other platforms which are cross-compiled on OSX, you must compile directly on Linux.

Once your PC is configured with Ubuntu 64bit (Desktop), install the following dependencies:

```
sudo apt-get install git
sudo apt-get install g++
sudo apt-get install cmake ninja-build
sudo apt-get install libboost-system-dev libboost-filesystem-dev
sudo apt-get install xorg-dev
```

Then you're ready to clone the repository:

```
git clone --recurse-submodules https://github.com/arielm/chronotext-cross
```

Finally, to be done once on this platform: [build the chronotext-cross library](https://github.com/arielm/chronotext-cross/wiki/How-to-rebuild-the-chronotext-cross-library).