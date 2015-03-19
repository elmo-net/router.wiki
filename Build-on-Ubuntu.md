# Setup

1. `sudo apt install git cmake libasio-dev`, assuming that either gcc or clang is available with C++11 support
2. `git clone http://github.com/elmo-net/overlay-routing`
3. `mkdir` for cmake binary folder, `cd` to it and `cmake $your-path-here` it. CMake uses Unix Makefiles on Linux, so 
4. `make all` to build it.