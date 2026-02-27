# cpsycle - Pure C rewrite of the Psycle tracker audio engine
#
# Builds the audio engine as static libraries for embedding in other projects.
# Only the core playback components are included (no UI, no external plugin loading).
#
# Targets exported:
#   cpsycle_container  - Data structures (list, hashtable, signal)
#   cpsycle_file       - File I/O and compression
#   cpsycle_dsp        - DSP operations, filters, resampling
#   cpsycle_thread     - Threading primitives
#   cpsycle_audio      - Audio engine core (player, sequencer, machines)
#
# Requirements:
#   - C11 compiler
#   - zlib (found via find_package)
#   - pthreads on Unix

cmake_minimum_required(VERSION 3.16)
project(cpsycle C)

find_package(ZLIB REQUIRED)

# Clang 16+ promotes some warnings to errors even with -w.
if(CMAKE_C_COMPILER_ID MATCHES "Clang")
    set(CPSYCLE_EXTRA_C_FLAGS
        -Wno-incompatible-function-pointer-types
        -Wno-int-conversion
        -Wno-implicit-function-declaration
    )
endif()

# --- cpsycle_container ---
file(GLOB CONTAINER_SOURCES "container/src/*.c")
add_library(cpsycle_container STATIC ${CONTAINER_SOURCES})
target_include_directories(cpsycle_container PUBLIC container/src)
set_target_properties(cpsycle_container PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(cpsycle_container PRIVATE ${CPSYCLE_EXTRA_C_FLAGS})

# --- cpsycle_file ---
file(GLOB FILE_SOURCES "file/src/*.c")
add_library(cpsycle_file STATIC ${FILE_SOURCES})
target_include_directories(cpsycle_file PUBLIC file/src)
target_link_libraries(cpsycle_file PUBLIC cpsycle_container ZLIB::ZLIB)
set_target_properties(cpsycle_file PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(cpsycle_file PRIVATE ${CPSYCLE_EXTRA_C_FLAGS})

# --- cpsycle_thread ---
file(GLOB THREAD_SOURCES "thread/src/*.c")
add_library(cpsycle_thread STATIC ${THREAD_SOURCES})
target_include_directories(cpsycle_thread PUBLIC thread/src)
set_target_properties(cpsycle_thread PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(cpsycle_thread PRIVATE ${CPSYCLE_EXTRA_C_FLAGS})

# --- cpsycle_dsp ---
file(GLOB DSP_SOURCES "dsp/src/*.c")
if(NOT CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64|amd64")
    list(FILTER DSP_SOURCES EXCLUDE REGEX ".*-sse2\\.c$")
endif()
add_library(cpsycle_dsp STATIC ${DSP_SOURCES})
target_include_directories(cpsycle_dsp PUBLIC dsp/src)
target_link_libraries(cpsycle_dsp PUBLIC cpsycle_container)
set_target_properties(cpsycle_dsp PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(cpsycle_dsp PRIVATE ${CPSYCLE_EXTRA_C_FLAGS})

# --- cpsycle_audio ---
file(GLOB AUDIO_SOURCES "audio/src/*.c")
add_library(cpsycle_audio STATIC ${AUDIO_SOURCES})
target_include_directories(cpsycle_audio PUBLIC audio/src driver)
target_link_libraries(cpsycle_audio PUBLIC
    cpsycle_dsp
    cpsycle_file
    cpsycle_thread
    cpsycle_container
)
set_target_properties(cpsycle_audio PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(cpsycle_audio PRIVATE ${CPSYCLE_EXTRA_C_FLAGS})

# Suppress warnings for all targets (this is third-party code)
foreach(tgt cpsycle_container cpsycle_file cpsycle_thread cpsycle_dsp cpsycle_audio)
    if(MSVC)
        get_target_property(opts ${tgt} COMPILE_OPTIONS)
        if(opts)
            list(FILTER opts EXCLUDE REGEX "^-W")
            set_target_properties(${tgt} PROPERTIES COMPILE_OPTIONS "${opts}")
        endif()
        target_compile_options(${tgt} PRIVATE /w)
    else()
        target_compile_options(${tgt} PRIVATE -w)
    endif()
endforeach()
