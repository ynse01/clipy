cmake_minimum_required(VERSION 3.16)
project(clipy LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Collect all .cpp files in this directory.
# CONFIGURE_DEPENDS re-runs the glob on build if files are added/removed.
# Use GLOB_RECURSE instead if you also want subdirectories.
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS "src/*.cpp")

# PipeWire is found through pkg-config (libpipewire-0.3.pc)
find_package(PkgConfig REQUIRED)
pkg_check_modules(PIPEWIRE REQUIRED IMPORTED_TARGET libpipewire-0.3)

add_executable(clipy ${SOURCES})
target_link_libraries(clipy PRIVATE PkgConfig::PIPEWIRE)
