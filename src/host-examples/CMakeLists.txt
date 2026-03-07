cmake_minimum_required(VERSION 3.20)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  project(chuck_host_examples
    VERSION 1.5.5.8
    DESCRIPTION "ChucK host embedding examples"
    LANGUAGES C CXX
  )
endif()

option(CHUCK_DEBUG "Enable ChucK debug macros" OFF)
option(CHUCK_STAT "Enable ChucK runtime stats tracking" OFF)
option(CHUCK_STRICT "Enable stricter compiler warnings" OFF)
option(CHUCK_USE_64_BIT_SAMPLE "Use 64-bit audio sample type" OFF)
option(CHUCK_USE_X11 "Enable X11 support on Linux" OFF)

set(_CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE_DEFAULT OFF)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  set(_CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE_DEFAULT ON)
endif()
option(CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE
  "Use system libsndfile (Linux makefile behavior)"
  ${_CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE_DEFAULT}
)

set(_CHUCK_EXAMPLES_ALSA_DEFAULT OFF)
set(_CHUCK_EXAMPLES_PULSE_DEFAULT OFF)
set(_CHUCK_EXAMPLES_JACK_DEFAULT OFF)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  set(_CHUCK_EXAMPLES_ALSA_DEFAULT ON)
  set(_CHUCK_EXAMPLES_PULSE_DEFAULT ON)
  set(_CHUCK_EXAMPLES_JACK_DEFAULT ON)
endif()
option(CHUCK_EXAMPLES_AUDIO_ALSA "Enable ALSA audio backend" ${_CHUCK_EXAMPLES_ALSA_DEFAULT})
option(CHUCK_EXAMPLES_AUDIO_PULSE "Enable PulseAudio backend" ${_CHUCK_EXAMPLES_PULSE_DEFAULT})
option(CHUCK_EXAMPLES_AUDIO_JACK "Enable JACK audio backend" ${_CHUCK_EXAMPLES_JACK_DEFAULT})

set(_CHUCK_EXAMPLES_WINDOWS_DS_DEFAULT OFF)
set(_CHUCK_EXAMPLES_WINDOWS_WASAPI_DEFAULT OFF)
set(_CHUCK_EXAMPLES_WINDOWS_ASIO_DEFAULT OFF)
if(WIN32)
  set(_CHUCK_EXAMPLES_WINDOWS_DS_DEFAULT ON)
  set(_CHUCK_EXAMPLES_WINDOWS_WASAPI_DEFAULT ON)
  # Keep ASIO opt-in by default so RtAudio chooses system devices first.
  set(_CHUCK_EXAMPLES_WINDOWS_ASIO_DEFAULT OFF)
endif()
option(CHUCK_EXAMPLES_WINDOWS_DS "Enable DirectSound backend in RtAudio" ${_CHUCK_EXAMPLES_WINDOWS_DS_DEFAULT})
option(CHUCK_EXAMPLES_WINDOWS_WASAPI "Enable WASAPI backend in RtAudio" ${_CHUCK_EXAMPLES_WINDOWS_WASAPI_DEFAULT})
option(CHUCK_EXAMPLES_WINDOWS_ASIO "Enable ASIO backend in RtAudio" ${_CHUCK_EXAMPLES_WINDOWS_ASIO_DEFAULT})

option(CHUCK_EXAMPLES_BUILD_1_MINIMAL "Build example-1-minimal" ON)
option(CHUCK_EXAMPLES_BUILD_2_AUDIO "Build example-2-audio" ON)
option(CHUCK_EXAMPLES_BUILD_3_GLOBALS "Build example-3-globals" ON)
option(CHUCK_EXAMPLES_BUILD_4_SHREDS "Build example-4-shreds" ON)
option(CHUCK_EXAMPLES_BUILD_5_CUSTOM_API "Build example-5-custom-api" ON)

set(CHUCK_EXAMPLES_CORE_SOURCES
  ../core/chuck.cpp
  ../core/chuck_absyn.cpp
  ../core/chuck_carrier.cpp
  ../core/chuck_compile.cpp
  ../core/chuck_dl.cpp
  ../core/chuck_emit.cpp
  ../core/chuck_errmsg.cpp
  ../core/chuck_frame.cpp
  ../core/chuck_globals.cpp
  ../core/chuck_instr.cpp
  ../core/chuck_io.cpp
  ../core/chuck_lang.cpp
  ../core/chuck_oo.cpp
  ../core/chuck_otf.cpp
  ../core/chuck_parse.cpp
  ../core/chuck_scan.cpp
  ../core/chuck_shell.cpp
  ../core/chuck_stats.cpp
  ../core/chuck_symbol.cpp
  ../core/chuck_table.cpp
  ../core/chuck_type.cpp
  ../core/chuck_ugen.cpp
  ../core/chuck_vm.cpp
  ../core/chuck_yacc.c
  ../core/hidio_sdl.cpp
  ../core/lo/address.c
  ../core/lo/blob.c
  ../core/lo/bundle.c
  ../core/lo/message.c
  ../core/lo/method.c
  ../core/lo/pattern_match.c
  ../core/lo/send.c
  ../core/lo/server.c
  ../core/lo/timetag.c
  ../core/midiio_rtmidi.cpp
  ../core/rtmidi.cpp
  ../core/uana_extract.cpp
  ../core/uana_xform.cpp
  ../core/ugen_filter.cpp
  ../core/ugen_osc.cpp
  ../core/ugen_stk.cpp
  ../core/ugen_xxx.cpp
  ../core/ulib_ai.cpp
  ../core/ulib_doc.cpp
  ../core/ulib_machine.cpp
  ../core/ulib_math.cpp
  ../core/ulib_opsc.cpp
  ../core/ulib_std.cpp
  ../core/util_buffers.cpp
  ../core/util_console.cpp
  ../core/util_hid.cpp
  ../core/util_math.cpp
  ../core/util_network.c
  ../core/util_opsc.cpp
  ../core/util_platforms.cpp
  ../core/util_raw.c
  ../core/util_serial.cpp
  ../core/util_string.cpp
  ../core/util_thread.cpp
  ../core/util_xforms.c
)

if(NOT WIN32)
  list(APPEND CHUCK_EXAMPLES_CORE_SOURCES ../core/lo/server_thread.c)
endif()

if(CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE)
  find_package(SndFile REQUIRED)
else()
  list(APPEND CHUCK_EXAMPLES_CORE_SOURCES ../core/util_sndfile.c)
endif()

add_library(chuck_example_core STATIC ${CHUCK_EXAMPLES_CORE_SOURCES})
target_include_directories(chuck_example_core PUBLIC
  .
  ..
  ../core
  ../core/lo
)
target_compile_features(chuck_example_core PUBLIC cxx_std_11)
target_compile_definitions(chuck_example_core PUBLIC HAVE_CONFIG_H)

if(CHUCK_DEBUG)
  target_compile_definitions(chuck_example_core PUBLIC __CHUCK_DEBUG__)
endif()

if(CHUCK_STAT)
  target_compile_definitions(chuck_example_core PUBLIC __CHUCK_STAT_TRACK__)
endif()

if(CHUCK_USE_64_BIT_SAMPLE)
  target_compile_definitions(chuck_example_core PUBLIC __CHUCK_USE_64_BIT_SAMPLE__)
endif()

if(CHUCK_STRICT)
  if(MSVC)
    target_compile_options(chuck_example_core PRIVATE /W4)
  else()
    target_compile_options(chuck_example_core PRIVATE -Wall)
  endif()
endif()

if(CHUCK_EXAMPLES_USE_SYSTEM_SNDFILE)
  target_compile_definitions(chuck_example_core PUBLIC __CK_SNDFILE_NATIVE__)
  target_link_libraries(chuck_example_core PUBLIC SndFile::sndfile)
endif()

if(CHUCK_USE_X11 AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
  target_compile_definitions(chuck_example_core PUBLIC __USE_X11__)
  target_link_libraries(chuck_example_core PUBLIC X11)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  target_compile_options(chuck_example_core PRIVATE -fno-strict-aliasing)

  if(CHUCK_EXAMPLES_AUDIO_ALSA)
    target_compile_definitions(chuck_example_core PUBLIC __LINUX_ALSA__)
    target_link_libraries(chuck_example_core PUBLIC asound)
  endif()

  if(CHUCK_EXAMPLES_AUDIO_PULSE)
    target_compile_definitions(chuck_example_core PUBLIC __LINUX_PULSE__)
    target_link_libraries(chuck_example_core PUBLIC pulse-simple pulse)
  endif()

  if(CHUCK_EXAMPLES_AUDIO_JACK)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(JACK REQUIRED IMPORTED_TARGET jack)
    target_compile_definitions(chuck_example_core PUBLIC __UNIX_JACK__)
    target_link_libraries(chuck_example_core PUBLIC PkgConfig::JACK)
  endif()

  target_link_libraries(chuck_example_core PUBLIC dl m pthread)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  target_compile_definitions(chuck_example_core PUBLIC __MACOSX_CORE__)
  target_link_libraries(chuck_example_core PUBLIC
    "-framework CoreAudio"
    "-framework CoreMIDI"
    "-framework CoreFoundation"
    "-framework IOKit"
    "-framework Carbon"
    "-framework AppKit"
    "-framework Foundation"
    m
  )
  target_link_options(chuck_example_core PRIVATE "-weak_framework" "MultitouchSupport")
endif()

if(WIN32)
  target_link_libraries(chuck_example_core PUBLIC
    dinput8
    dxguid
    wsock32
    ws2_32
    iphlpapi
    winmm
  )

  if(MSVC)
    target_compile_definitions(chuck_example_core PUBLIC _CRT_SECURE_NO_WARNINGS)
  endif()
endif()

set(CHUCK_EXAMPLES_RTAUDIO_SOURCES ../host/RtAudio/RtAudio.cpp)
if(WIN32 AND CHUCK_EXAMPLES_WINDOWS_ASIO)
  list(APPEND CHUCK_EXAMPLES_RTAUDIO_SOURCES
    ../host/RtAudio/include/asio.cpp
    ../host/RtAudio/include/asiodrivers.cpp
    ../host/RtAudio/include/asiolist.cpp
    ../host/RtAudio/include/iasiothiscallresolver.cpp
  )
endif()

add_library(chuck_example_rtaudio STATIC ${CHUCK_EXAMPLES_RTAUDIO_SOURCES})
target_include_directories(chuck_example_rtaudio PUBLIC
  ../host/RtAudio
  ../host/RtAudio/include
)
target_compile_features(chuck_example_rtaudio PUBLIC cxx_std_11)

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  if(CHUCK_EXAMPLES_AUDIO_ALSA)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __LINUX_ALSA__)
    target_link_libraries(chuck_example_rtaudio PUBLIC asound)
  endif()
  if(CHUCK_EXAMPLES_AUDIO_PULSE)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __LINUX_PULSE__)
    target_link_libraries(chuck_example_rtaudio PUBLIC pulse-simple pulse)
  endif()
  if(CHUCK_EXAMPLES_AUDIO_JACK)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(JACK REQUIRED IMPORTED_TARGET jack)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __UNIX_JACK__)
    target_link_libraries(chuck_example_rtaudio PUBLIC PkgConfig::JACK)
  endif()
  target_link_libraries(chuck_example_rtaudio PUBLIC pthread dl)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  target_compile_definitions(chuck_example_rtaudio PUBLIC __MACOSX_CORE__)
  target_link_libraries(chuck_example_rtaudio PUBLIC
    "-framework CoreAudio"
    "-framework CoreFoundation"
  )
endif()

if(WIN32)
  if(CHUCK_EXAMPLES_WINDOWS_DS)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __WINDOWS_DS__)
    target_link_libraries(chuck_example_rtaudio PUBLIC dsound dinput8 dxguid)
  endif()
  if(CHUCK_EXAMPLES_WINDOWS_WASAPI)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __WINDOWS_WASAPI__)
  endif()
  if(CHUCK_EXAMPLES_WINDOWS_ASIO)
    target_compile_definitions(chuck_example_rtaudio PUBLIC __WINDOWS_ASIO__)
  endif()
endif()

function(add_chuck_host_example target_name source_file use_rtaudio)
  add_executable(${target_name} ${source_file})
  target_link_libraries(${target_name} PRIVATE chuck_example_core)
  if(use_rtaudio)
    target_link_libraries(${target_name} PRIVATE chuck_example_rtaudio)
  endif()
  target_compile_features(${target_name} PRIVATE cxx_std_11)
  target_include_directories(${target_name} PRIVATE
    ../core
    ../core/lo
    ../host/RtAudio
    ../host/RtAudio/include
  )
  set_target_properties(${target_name} PROPERTIES
    VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
  )

  add_custom_target(run-${target_name}
    COMMAND $<TARGET_FILE:${target_name}>
    DEPENDS ${target_name}
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    USES_TERMINAL
  )
endfunction()

if(CHUCK_EXAMPLES_BUILD_1_MINIMAL)
  add_chuck_host_example(example-1-minimal example-1-minimal.cpp FALSE)
endif()

if(CHUCK_EXAMPLES_BUILD_2_AUDIO)
  add_chuck_host_example(example-2-audio example-2-audio.cpp TRUE)
endif()

if(CHUCK_EXAMPLES_BUILD_3_GLOBALS)
  add_chuck_host_example(example-3-globals example-3-globals.cpp TRUE)
endif()

if(CHUCK_EXAMPLES_BUILD_4_SHREDS)
  add_chuck_host_example(example-4-shreds example-4-shreds.cpp TRUE)
endif()

if(CHUCK_EXAMPLES_BUILD_5_CUSTOM_API)
  add_chuck_host_example(example-5-custom-api example-5-custom-api.cpp TRUE)
endif()
