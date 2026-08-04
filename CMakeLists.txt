cmake_minimum_required(VERSION 4.4.2)
project(
  umka
  VERSION 1.5.6
  DESCRIPTION "Umka: a statically typed embeddable scripting language "
  LANGUAGES C)
set(CMAKE_EXPERIMENTAL_FIND_CPS_PACKAGES ON)
include(CTest)
include(GNUInstallDirs)
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_EXTENSIONS ON)
include("options.cmake")
add_subdirectory(src)
if(BUILD_TESTS)
  add_subdirectory(tests)
endif()
if(BUILD_BENCHMARKS)
  add_subdirectory(benchmarks)
endif()
if(BUILD_EXAMPLES)
  add_subdirectory(examples)
endif()
