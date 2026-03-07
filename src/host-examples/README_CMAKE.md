# ChucK Host Examples (CMake)

This folder contains host-app embedding examples for ChucK and a dedicated `CMakeLists.txt` to build each example as an independent target.

## Prerequisites

- CMake 3.20+
- A C/C++ toolchain
  - Windows: Visual Studio 2022 (or compatible MSVC)
  - Linux/macOS: GCC/Clang

## Configure

From `src/host-examples`:

```powershell
cmake -S . -B build
```

## Build Single Example Targets

```powershell
cmake --build build --config Release --target example-1-minimal
cmake --build build --config Release --target example-2-audio
cmake --build build --config Release --target example-3-globals
cmake --build build --config Release --target example-4-shreds
cmake --build build --config Release --target example-5-custom-api
```

## Run Single Example Targets

Run targets are provided for convenience:

```powershell
cmake --build build --config Release --target run-example-1-minimal
cmake --build build --config Release --target run-example-2-audio
cmake --build build --config Release --target run-example-3-globals
cmake --build build --config Release --target run-example-4-shreds
cmake --build build --config Release --target run-example-5-custom-api
```

## Build Opt-Ins

### Per-example toggles

- `CHUCK_EXAMPLES_BUILD_1_MINIMAL`
- `CHUCK_EXAMPLES_BUILD_2_AUDIO`
- `CHUCK_EXAMPLES_BUILD_3_GLOBALS`
- `CHUCK_EXAMPLES_BUILD_4_SHREDS`
- `CHUCK_EXAMPLES_BUILD_5_CUSTOM_API`

Example:

```powershell
cmake -S . -B build `
  -DCHUCK_EXAMPLES_BUILD_1_MINIMAL=ON `
  -DCHUCK_EXAMPLES_BUILD_2_AUDIO=OFF `
  -DCHUCK_EXAMPLES_BUILD_3_GLOBALS=OFF `
  -DCHUCK_EXAMPLES_BUILD_4_SHREDS=OFF `
  -DCHUCK_EXAMPLES_BUILD_5_CUSTOM_API=OFF
```

### Shared ChucK toggles

- `CHUCK_DEBUG`
- `CHUCK_STAT`
- `CHUCK_STRICT`
- `CHUCK_USE_64_BIT_SAMPLE`
- `CHUCK_USE_X11` (Linux only)
- `CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE`

### Audio backend toggles

Linux:
- `CHUCK_EXAMPLES_AUDIO_ALSA`
- `CHUCK_EXAMPLES_AUDIO_PULSE`
- `CHUCK_EXAMPLES_AUDIO_JACK`

Windows:
- `CHUCK_EXAMPLES_WINDOWS_DS`
- `CHUCK_EXAMPLES_WINDOWS_WASAPI`
- `CHUCK_EXAMPLES_WINDOWS_ASIO`

macOS:
- CoreAudio is enabled through platform defaults.

## Windows ASIO Note (Important)

By default, ASIO is **OFF** for host examples so RtAudio will prefer system backends (WASAPI/DirectSound) and default system devices.

If ASIO is enabled, RtAudio may probe ASIO drivers first, which can produce startup errors when unavailable/offline devices exist (for example stale Focusrite/JackRouter ASIO entries).

To force system backends:

```powershell
cmake -S . -B build `
  -DCHUCK_EXAMPLES_WINDOWS_ASIO=OFF `
  -DCHUCK_EXAMPLES_WINDOWS_WASAPI=ON `
  -DCHUCK_EXAMPLES_WINDOWS_DS=ON
```

## Notes

- `example-1-minimal` does not use RtAudio directly.
- `example-2` through `example-5` link against RtAudio.
- `lo/server_thread.c` is not compiled on Windows in this host-examples CMake setup, matching the parent CLI CMake behavior.
