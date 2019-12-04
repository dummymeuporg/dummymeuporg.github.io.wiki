## Compilers

For this guide, unless you are experimented enough to go on your own, we recommend using the Microsoft Visual C++ compiler. You can still choose whichever compiler you like, though. The more diverse compilers there are, the better for us, since we would produce portable code and thus not stick to any single version.

### Visual Studio 2019 (Community Edition)

At the time, the latest version of Visual Studio is 2019. Grab it here: 

If you feel that VS is too much of a burden, then you might want to stick with [build tools for Visual Studio 2019](https://visualstudio.microsoft.com/fr/downloads/) only.

## CMake

Get cmake: https://cmake.org/download/

## Boost

Get boost: https://sourceforge.net/projects/boost/files/boost-binaries/

 * [Install boost on Windows](Install-boost-on-Windows)

## Lua

Get [Lua5.3.x for Windows compiled with MSVC 14.1](https://sourceforge.net/projects/luabinaries/files/5.3.5/Windows%20Libraries/Static/lua-5.3.5_Win64_vc14_lib.zip/download). Extract it into some well known location (e.g. `C:\lua53`) and let CMake know where it is located.