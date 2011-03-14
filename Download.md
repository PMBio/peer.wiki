PEER is available in different ways.
Below a list of ways to access the PEER source code and binaries:

## Source code distribution ##
[[peer_0.1.tar.gz|http://www.stegle.info/software/FAQTL/peer_0.1.tar.gz]]

##R interface##
* CRAN [binary]

##Python interface##
For Python please download the source distribution.

## Standalone binaries ##

* TODO: list of binaries for different platforms

# Installation instructions #

## Dependencies ##

* cmake (http://www.cmake.org/)
* optional (R/python API)
* SWIG
* python/numpy
* R

## Instructions ##

The PEER installation tree is based on cmake.

1. Create a target directory for the build tree
`mkdir build`

2. go to the build directory and call cmake
`cd build
cmake ./..`

3. Make and install PEER
`make 
make install`


##Troubleshooting and further details##

* Installing peer binaries:
If make is called with the "install" flag; the standard behviour is to install a peer binary and the peer C++     library to the system-wide targets.
Use `cmake ./.. -DCMAKE_INSTALL_PREFIX=~/my_software/peer` or equivalent to specify your own build target.

* Python module
The python module is not affected by `CMAKE_INSTALL_PREFIX`. Instead, cmake tries to build the python module and installs it using the python version which is in the path when using the command `python`.
You can specify your own python binary by editing `CMakeLists.txt`.
The python interface requires a recent numpy version.

*R module
TODO: Matias
