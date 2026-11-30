# =============================================================================
# Sim Theme Park (Gold Edition 2.0) - static recompilation host (32-bit, MSVC x86)
#
#   py -3 tools/catalog.py && py -3 run_lift.py
#   build.cmd                # vcvarsall amd64_x86 + CMake + Ninja -> build/simthemepark.exe
#   build\simthemepark.exe --run
# =============================================================================
cmake_minimum_required(VERSION 3.20)
# The C runtime linked in: a test VM has no 32-bit VC++ redistributable.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
project(simthemepark C)

if(NOT CMAKE_SIZEOF_VOID_P EQUAL 4)
  message(FATAL_ERROR "the host must be 32-bit: use build.cmd (vcvarsall amd64_x86)")
endif()
if(NOT MSVC)
  message(FATAL_ERROR "runtime/native32 is MSVC x86 inline assembly")
endif()
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE RelWithDebInfo)
endif()

set(PCRECOMP "${CMAKE_SOURCE_DIR}/../pcrecomp" CACHE PATH "pcrecomp checkout")
# The generated C optimised (/O2) by default: the front end runs at about 40
# frames a second instead of 6. It is slow to compile with MSVC (over half an
# hour; about a minute with clang-cl on the farm); -DPCRECOMP_GEN_OPT=OFF
# builds it at /Od in a minute or two.
set(PCRECOMP_GEN_OPT ON CACHE BOOL "optimise the generated C (slow to compile)")
include(${PCRECOMP}/cmake/pcrecomp_gen.cmake)

add_executable(simthemepark
  src/runtime/host.c
  ${PCRECOMP}/runtime/native32/native32.c
  ${PCRECOMP}/runtime/native32/modules32.c
  ${PCRECOMP}/runtime/recomp32/image_loader.c
  ${PCRECOMP}/runtime/recomp32/recomp_trace.c
)
pcrecomp_gen_sources(simthemepark)
target_include_directories(simthemepark PRIVATE
  src/runtime src/recomp/gen ${PCRECOMP}/runtime/native32 ${PCRECOMP}/runtime/recomp32)
target_compile_definitions(simthemepark PRIVATE RECOMP_RETADDR=0u _CRT_SECURE_NO_WARNINGS
                                                RECOMP_FLAT_MEMORY RECOMP_LOCAL_REGS)
# Linked high and not relocatable, so the guest's 0x00400000..0x00BC6000 is
# free. /NXCOMPAT is load-bearing: a native call into guest code faults, and
# that fault is the callback trampoline.
target_link_options(simthemepark PRIVATE /BASE:0x60000000 /FIXED:NO /DYNAMICBASE:NO
                                         /NXCOMPAT /LARGEADDRESSAWARE /STACK:0x40000
                                         /MANIFESTUAC:NO /MAP)
set_source_files_properties(src/runtime/host.c PROPERTIES COMPILE_OPTIONS "/W3")
target_link_libraries(simthemepark PRIVATE user32 gdi32 kernel32 winmm advapi32)

# The window: pcrecomp's shared presenter (docs/PRESENT.md), fed the frames the
# game blits to its window (native32_on_present_take, host.c). --classic: none of it.
include(${PCRECOMP}/cmake/pcrecomp_present.cmake)
pcrecomp_present(simthemepark)

option(STP_TRACE "record a ring buffer of lifted function entries" OFF)
if(STP_TRACE)
  target_compile_definitions(simthemepark PRIVATE RECOMP_TRACE=1)
endif()
