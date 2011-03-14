## Dependencies ##

PEER depends on a small number of freely downloadable pieces of software:

* cmake (http://www.cmake.org/)
* optional (R/python API)
* SWIG
* python/numpy
* R

## Installing ##

The PEER installation tree is based on cmake.
To install PEER, first create a target directory for the build tree

`mkdir build`

Then go to the build directory and call cmake

`cd build`

`cmake ./..`

Finally, compile and install PEER

`make `

`make install`


## Troubleshooting and further details ##

* Installing peer binaries. If `make` is called with the `install` flag, the standard behaviour is to install a peer binary and the peer C++ library to the system-wide targets. Use `cmake ./.. -DCMAKE_INSTALL_PREFIX=~/my_software/peer` or equivalent to specify your own build target.
* Python module. The python module is not affected by `CMAKE_INSTALL_PREFIX`. Instead, cmake tries to build the python module and installs it using the python version which is in the path when using the command `python`. You can specify your own python binary by editing `CMakeLists.txt`. The python interface requires a recent numpy version.
* R module. TODO: Matias
