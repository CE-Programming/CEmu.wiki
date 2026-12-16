CEmu uses animated PNG (APNG) for [screen recordings](https://github.com/CE-Programming/CEmu/wiki/Screen-Captures). The standard [CMake presets](https://github.com/CE-Programming/CEmu/wiki/Building-CEmu) build libpng with the matching APNG patch automatically. You can use those presets even if you have no system copy of libpng.

## Using system libraries

If you select system libpng, CMake checks for APNG read and write support. When those checks fail, CEmu can still save individual PNG screenshots, but recording is disabled.

To use the patched libpng alongside other system libraries, configure a fresh build directory from the repository root. This example assumes you have the other [required development packages](https://github.com/CE-Programming/CEmu/blob/master/docs/build-cmake.md#use-system-dependencies).

```sh
cmake -S gui/qt -B gui/qt/CEmu.build/system-apng -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCEMU_DEPENDENCY_PROVIDER=system \
  -DCEMU_LIBPNG_PROVIDER=cpm
cmake --build gui/qt/CEmu.build/system-apng --parallel
```

This downloads libpng and applies the patch inside the build tree. It leaves the system library in place. If you also want CPM to supply zlib, add `-DCEMU_ZLIB_PROVIDER=cpm` when configuring.

See [CEmuDependencies.cmake](https://github.com/CE-Programming/CEmu/blob/master/gui/qt/cmake/CEmuDependencies.cmake) for the pinned libpng version and [the build guide](https://github.com/CE-Programming/CEmu/blob/master/docs/build-cmake.md#caching-installation-and-dependency-updates) for instructions on updating the patch.
