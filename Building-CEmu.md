This guide covers the **CEmu 3.0 desktop app** on Windows, macOS, and Linux.
The project includes [CPM.cmake](https://github.com/cpm-cmake/CPM.cmake), which downloads and builds Qt 6 and the other dependencies, including libpng with animated PNG support.
You don't need to install Qt or vcpkg separately (in fact, since CEmu v3.0, vcpkg is not used anymore).

## 1. Install the build tools

You need Git, [CMake 3.24 or newer](https://cmake.org/download/), [Ninja](https://ninja-build.org/), `patch`, and a compiler with C11 and C++20 support.
The first build needs an internet connection to download the dependencies.

### Windows

Install Visual Studio 2022 or newer with **Desktop development with C++** and the Windows SDK.
Install Git for Windows (which includes `patch.exe`) and Perl.
Open a **Developer Command Prompt** or **Developer PowerShell** configured for the target architecture (x64 or ARM64).
Check that `cmake --version` and `ninja --version` work in that shell.

### macOS

The bundled Qt requires macOS 14.4 or newer. Install the Xcode Command Line Tools with the macOS 15 SDK or newer.
Homebrew users can install the remaining tools with this command.

```sh
brew install cmake ninja pkg-config
```

### Linux

Install the development headers for D-Bus, Fontconfig, FreeType, X11/XCB, xkbcommon, and udev.
On Ubuntu, the following commands install the toolchain and the packages used by the [Linux workflow](https://github.com/CE-Programming/CEmu/blob/master/.github/workflows/build.linux.workflow.yml).

```sh
sudo apt-get update
sudo apt-get install build-essential git cmake ninja-build pkg-config patch perl \
  libdbus-1-dev libfontconfig1-dev libfreetype6-dev libxcb-cursor-dev \
  '^libxcb.*-dev' libx11-xcb-dev libglu1-mesa-dev libxrender-dev libxi-dev \
  libxkbcommon-dev libxkbcommon-x11-dev libegl1-mesa-dev libudev-dev libusb-1.0-0-dev
```

Check `cmake --version` before continuing. Ubuntu 22.04 ships CMake 3.22, so install a newer version there.

## 2. Get the source

Clone the repository with its `zdis` submodule and enter the Qt frontend directory.

```sh
git clone --recurse-submodules https://github.com/CE-Programming/CEmu.git
cd CEmu/gui/qt
```

If you already have a clone, run `git submodule update --init --recursive` from the repository root, then `cd gui/qt`.

## 3. Configure and build

Run the two commands for your platform from `gui/qt`. On a fresh checkout, **CMake builds Qt during configuration**, which can take a while.
CMake prints `Reusing Qt` on subsequent runs with the same toolchain and settings.

### Windows (x64)

```sh
cmake --preset Win-x64
cmake --build --preset Win-x64-Release --parallel
```

On Windows ARM64, replace `Win-x64` with `Win-arm64` in both commands.

### macOS (Apple silicon)

```sh
cmake --preset Mac-arm64
cmake --build --preset Mac-arm64-Release --parallel
```

On an Intel Mac, replace `Mac-arm64` with `Mac-x64` in both commands.

### Linux (x64)

```sh
cmake --preset Linux-x64
cmake --build --preset Linux-x64-Release --parallel
```

For shared Qt libraries, replace `Linux-x64` with `Linux-x64-Dynamic` in both commands.

## 4. Run CEmu

You can run CEmu directly from the build directory. The paths below are relative to `gui/qt`.

| Platform | Release build |
| --- | --- |
| Windows x64 | `CEmu.build/cpm/Win-x64/Release/CEmu.exe` |
| Windows ARM64 | `CEmu.build/cpm/Win-arm64/Release/CEmu.exe` |
| Apple silicon Mac | `CEmu.build/cpm/Mac-arm64/Release/CEmu.app` |
| Intel Mac | `CEmu.build/cpm/Mac-x64/Release/CEmu.app` |
| Linux x64 | `CEmu.build/cpm/Linux-x64/Release/CEmu` |
| Linux x64 with shared Qt | `CEmu.build/cpm/Linux-x64-Dynamic/Release/CEmu` |

On first launch, follow the [setup wizard](https://github.com/CE-Programming/CEmu/wiki#running) to load a ROM from your calculator.

## Development builds and troubleshooting

- **Rebuilding after a code change** — Repeat the `cmake --build` command.
- **Debugging** — Replace `-Release` in the build preset with `-Debug` for a debug build or `-RelWithDebInfo` for an optimized build with debug symbols. The output directory changes to match.
- **Using an IDE** — Open `gui/qt/CMakeLists.txt` as a CMake project and select the matching configure and build presets.
- **Preset not found** — Run `cmake --list-presets=all` in `gui/qt` to see the presets available on your host.
- **Missing zdis** — Run `git submodule update --init --recursive` from the repository root.
- **Upgrading from v2.0** — Use the new presets in a fresh build directory. An old CMake cache can still point to a vcpkg toolchain.
- **Already have Qt 6?** — Follow the [installed Qt instructions](https://github.com/CE-Programming/CEmu/blob/master/docs/build-cmake.md#use-an-installed-qt) to configure a fresh build directory with `-DCEMU_QT_PROVIDER=system`. CPM still supplies the other libraries.

See the [full CMake build guide](https://github.com/CE-Programming/CEmu/blob/master/docs/build-cmake.md) for examples using an installed Qt, individual dependency options, caching, installation, and packaging.
