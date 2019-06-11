Boost is a famous C++ framework that let software developers use bunch of useful tools uncovered by the C++ standard library.

Among the different projects within DummyMeuporg, the Boost components used are:

* system: everything that is related to the Boost core fall within this category (e.g. **asio**)
* filesystem: useful helpers for filesystem manipulation (**NOTE:** shall be replace by the standard [filesystem](https://en.cppreference.com/w/cpp/header/filesystem) library).

This page explains how to install **Boost** on a Windows desktop in order to compile the different projects.

1. Download Boost 1.69.0
2. Extract the folder to `C:\` (for instance)
3. Open a command line prompt then:
  * Run `bootstrap.bat`
  * Run : 
    * `b2 address-model=32 --toolset=msvc-14.11 --build-dir=build/x86` for 32-bit mode
    * `b2 address-model=64 --toolset=msvc-14.11 --build-dir=build/x64` for 64-bit mode

The latest operations will compile boost for Intel x86 and x64 architectures. This might take some time, so feel free to pour yourself some coffee or watch the pane which is bu

O.K., actually the solution is way simpler:

https://sourceforge.net/projects/boost/files/boost-binaries/1.69.0/boost_1_69_0-msvc-14.1-64.exe/download

https://sourceforge.net/projects/boost/files/boost-binaries/1.69.0/boost_1_69_0-msvc-14.1-32.exe/download