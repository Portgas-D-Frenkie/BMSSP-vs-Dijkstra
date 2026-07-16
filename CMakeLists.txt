cmake_minimum_required(VERSION 3.28)
project(bmssp_vs_dijkstra)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

message(STATUS "C++ VERSION: ${CMAKE_CXX_STANDARD}")

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()
set(CMAKE_CXX_FLAGS_RELEASE "-O3")

# Demo minima de uso de la libreria BMSSP (single_include/bmssp.hpp)
add_executable(main main.cpp)
target_include_directories(main PRIVATE ${CMAKE_SOURCE_DIR})

# Suite de experimentos: genera experiment_results.csv
add_executable(experiments experiments.cpp)
target_include_directories(experiments PRIVATE ${CMAKE_SOURCE_DIR})
target_compile_options(experiments PRIVATE -O3)
