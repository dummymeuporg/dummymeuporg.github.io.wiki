Boost is a famous C++ framework that let software developers use bunch of useful tools uncovered by the C++ standard library.

Among the different projects within DummyMeuporg, the Boost components used are:

* system: everything that is related to the Boost core fall within this category (e.g. **asio**)
* filesystem: useful helpers for filesystem manipulation (**NOTE:** shall be replace by the standard [filesystem](https://en.cppreference.com/w/cpp/header/filesystem) library).

This page explains how to install **Boost** on a Windows desktop in order to compile the different projects.

1. Download Boost 1.69.0
2. Extract the folder to `C:\` (for instance)
3. Open a command line prompt then:

  a. Run `bootstrap.bat`
  b. Run : 
    * `b2 --build-dir=build/x86 address-model=32 threading=multi --build-type=complete --stagedir=./stage/x86 --toolset=msvc-14.2 -j 12`
    * `b2 --build-dir=build/x64 address-model=64 threading=multi --build-type=complete --stagedir=./stage/x64 --toolset=msvc-14.2 -j 12`

The latest operations will compile boost for Intel x86 and x64 architectures. This might take some time, so feel free to pour yourself some coffee or watch the pane which is bu