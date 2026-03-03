cmake_minimum_required(VERSION 4.0)

project(chuck
  VERSION 1.5.5.8
  DESCRIPTION "ChucK programming language interpreter and VM"
  LANGUAGES C CXX
)

option(CHUCK_DEBUG "Enable ChucK debug macros" OFF)
option(CHUCK_STAT "Enable ChucK runtime stats tracking" OFF)
option(CHUCK_STRICT "Enable stricter compiler warnings" OFF)
option(CHUCK_USE_64_BIT_SAMPLE "Use 64-bit audio sample type" OFF)
option(CHUCK_USE_X11 "Enable X11 support on Linux" OFF)

set(_CHUCK_USE_SYSTEM_SNDFILE_DEFAULT OFF)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  set(_CHUCK_USE_SYSTEM_SNDFILE_DEFAULT ON)
endif()
option(CHUCK_USE_SYSTEM_SNDFILE
  "Use system libsndfile (Linux makefile behavior)"
  ${_CHUCK_USE_SYSTEM_SNDFILE_DEFAULT}
)

set(_CHUCK_ALSA_DEFAULT OFF)
set(_CHUCK_PULSE_DEFAULT OFF)
set(_CHUCK_JACK_DEFAULT OFF)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  set(_CHUCK_ALSA_DEFAULT ON)
  set(_CHUCK_PULSE_DEFAULT ON)
  set(_CHUCK_JACK_DEFAULT ON)
endif()
option(CHUCK_AUDIO_ALSA "Enable ALSA audio backend" ${_CHUCK_ALSA_DEFAULT})
option(CHUCK_AUDIO_PULSE "Enable PulseAudio backend" ${_CHUCK_PULSE_DEFAULT})
option(CHUCK_AUDIO_JACK "Enable JACK audio backend" ${_CHUCK_JACK_DEFAULT})

set(CHUCK_SOURCES
  core/chuck.cpp
  core/chuck_absyn.cpp
  core/chuck_carrier.cpp
  core/chuck_compile.cpp
  core/chuck_dl.cpp
  core/chuck_emit.cpp
  core/chuck_errmsg.cpp
  core/chuck_frame.cpp
  core/chuck_globals.cpp
  core/chuck_instr.cpp
  core/chuck_io.cpp
  core/chuck_lang.cpp
  core/chuck_oo.cpp
  core/chuck_otf.cpp
  core/chuck_parse.cpp
  core/chuck_scan.cpp
  core/chuck_shell.cpp
  core/chuck_stats.cpp
  core/chuck_symbol.cpp
  core/chuck_table.cpp
  core/chuck_type.cpp
  core/chuck_ugen.cpp
  core/chuck_vm.cpp
  core/chuck_yacc.c
  core/hidio_sdl.cpp
  core/lo/address.c
  core/lo/blob.c
  core/lo/bundle.c
  core/lo/message.c
  core/lo/method.c
  core/lo/pattern_match.c
  core/lo/send.c
  core/lo/server.c
  core/lo/timetag.c
  core/midiio_rtmidi.cpp
  core/rtmidi.cpp
  core/uana_extract.cpp
  core/uana_xform.cpp
  core/ugen_filter.cpp
  core/ugen_osc.cpp
  core/ugen_stk.cpp
  core/ugen_xxx.cpp
  core/ulib_ai.cpp
  core/ulib_doc.cpp
  core/ulib_machine.cpp
  core/ulib_math.cpp
  core/ulib_opsc.cpp
  core/ulib_std.cpp
  core/util_buffers.cpp
  core/util_console.cpp
  core/util_hid.cpp
  core/util_math.cpp
  core/util_network.c
  core/util_opsc.cpp
  core/util_platforms.cpp
  core/util_raw.c
  core/util_serial.cpp
  core/util_string.cpp
  core/util_thread.cpp
  core/util_xforms.c
  host/chuck_audio.cpp
  host/chuck_console.cpp
  host/chuck_main.cpp
  host/RtAudio/RtAudio.cpp
)

if(CHUCK_USE_SYSTEM_SNDFILE)
  find_package(SndFile REQUIRED)
else()
  list(APPEND CHUCK_SOURCES core/util_sndfile.c)
endif()

add_executable(chuck ${CHUCK_SOURCES})

target_include_directories(chuck PRIVATE
  .
  core
  core/lo
  host/RtAudio
  host/RtAudio/include
)

target_compile_features(chuck PRIVATE cxx_std_11)
target_compile_definitions(chuck PRIVATE HAVE_CONFIG_H)

if(CHUCK_DEBUG)
  target_compile_definitions(chuck PRIVATE __CHUCK_DEBUG__)
endif()

if(CHUCK_STAT)
  target_compile_definitions(chuck PRIVATE __CHUCK_STAT_TRACK__)
endif()

if(CHUCK_USE_64_BIT_SAMPLE)
  target_compile_definitions(chuck PRIVATE __CHUCK_USE_64_BIT_SAMPLE__)
endif()

if(CHUCK_STRICT)
  if(MSVC)
    target_compile_options(chuck PRIVATE /W4)
  else()
    target_compile_options(chuck PRIVATE -Wall)
  endif()
endif()

if(CHUCK_USE_X11 AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
  target_compile_definitions(chuck PRIVATE __USE_X11__)
  target_link_libraries(chuck PRIVATE X11)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  target_compile_options(chuck PRIVATE -fno-strict-aliasing)

  if(CHUCK_AUDIO_ALSA)
    target_compile_definitions(chuck PRIVATE __LINUX_ALSA__)
    target_link_libraries(chuck PRIVATE asound)
  endif()

  if(CHUCK_AUDIO_PULSE)
    target_compile_definitions(chuck PRIVATE __LINUX_PULSE__)
    target_link_libraries(chuck PRIVATE pulse-simple pulse)
  endif()

  if(CHUCK_AUDIO_JACK)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(JACK REQUIRED IMPORTED_TARGET jack)
    target_compile_definitions(chuck PRIVATE __UNIX_JACK__)
    target_link_libraries(chuck PRIVATE PkgConfig::JACK)
  endif()

  target_link_libraries(chuck PRIVATE dl m pthread)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  target_compile_definitions(chuck PRIVATE __MACOSX_CORE__)
  target_link_libraries(chuck PRIVATE
    "-framework CoreAudio"
    "-framework CoreMIDI"
    "-framework CoreFoundation"
    "-framework IOKit"
    "-framework Carbon"
    "-framework AppKit"
    "-framework Foundation"
    m
  )
  target_link_options(chuck PRIVATE "-weak_framework" "MultitouchSupport")
endif()

if(WIN32)
  target_compile_definitions(chuck PRIVATE __WINDOWS_DS__)
  target_link_libraries(chuck PRIVATE
    dsound
    dinput8
    dxguid
    wsock32
    ws2_32
    iphlpapi
    winmm
  )

  if(MSVC)
    target_compile_definitions(chuck PRIVATE _CRT_SECURE_NO_WARNINGS)
  endif()
endif()

if(CHUCK_USE_SYSTEM_SNDFILE)
  target_compile_definitions(chuck PRIVATE __CK_SNDFILE_NATIVE__)
  target_link_libraries(chuck PRIVATE SndFile::sndfile)
endif()
