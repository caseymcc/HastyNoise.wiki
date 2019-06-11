# Welcome to the HastyNoise wiki!

## Compiling:
HastyNoise uses [cmake](https://cmake.org/) and [hunter](https://github.com/ruslo/hunter) (cmake package handler) for compilation. HastyNoise is also a package in hunter so if you are already using cmake/hunter adding HastyNoise to your application is as simple as adding the following to you CMakeLists.txt file and generating with cmake. HastyNoise will be downloadeda and compiled then linked into you application.

```
hunter_add_package(HastyNoise)
find_package(HastyNoise CONFIG REQUIRED)

add_executable(hastynoise_test main.cpp)
target_link_libraries(hastynoise_test HastyNoise::hastyNoise)
```

If you would like to compile HastyNoise manually then you will need [cmake 3.1+](https://cmake.org/download/) then you can clone the repo and run cmake inside the repo directory

```
//On Windows
cmake -H. -Bbuild -G "Visual Studio 14 2015 Win64" //for MSVS 2015
or
cmake -H. -Bbuild -G "Visual Studio 15 2017 Win64" //for MSVS 2017

cmake --build build

//Most other platforms
cmake -H. -Bbuild
cmake --build build
```

Additional cmake options that can be added to the cmake commandline via -D{option}
```
HN_BUILD_APP - (default:OFF) build test app for performance and confirmation testing
HN_PREVIEW_APP - (default:ON) builds preview app
HN_FAST_INVSQRT - (default:OFF) Uses fast but approximate invsqrt for non SIMD function calls
```

i.e
```
//turn on test app and build (on windows using MSVS 2015)
cmake -H. -Bbuild -G "Visual Studio 15 2017 Win64" -DHN_BUILD_APP=ON
cmake --build build
```