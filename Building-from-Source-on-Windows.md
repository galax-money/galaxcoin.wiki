What do you need?
* Visual Studio 2015 (Community Edition is sufficient) [Download](https://my.visualstudio.com/Downloads?q=visual%20studio%202015&wt.mc_id=o~msft~vscom~older-downloads)
* CMake [Download](https://cmake.org/download/)
* Boost 1.63 [Download](https://dl.bintray.com/boostorg/release/1.63.0/binaries/boost_1_63_0-msvc-14.0-64.exe)

Steps to compile it:
* Clone/download repository
* set the following Environment Variables:
1. BOOST_ROOTDIR <- should point to the directory where you've installed boost + /boost/
2. BOOST_INCLUDEDIR <- should point to the directory where you've installed boost
3. BOOST_LIBRARYDIR <- should point to the directory where you've installed boost + /lib64-msvc-14.0/
* go into directory where you've downloaded the repository
* create a folder named build (e.g. mkdir build)
* execute 
`cmake -G "Visual Studio 14 Win64" ..`
* open the newly created solution file with Visual Studio and Build it
* the binaries can be found in build/src/Release