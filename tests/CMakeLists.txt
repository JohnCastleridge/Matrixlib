cmake_minimum_required(VERSION 3.16)
project(MatrixLib VERSION 0.1.0 LANGUAGES CXX)

# 1. Define a "header-only" library (nothing to compile by itself)
add_library(matrix_lib INTERFACE)

# 2. Tell the compiler where to look when code writes #include <mat/core.hpp>
target_include_directories(matrix_lib INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# 3. Require at least C++20
target_compile_features(matrix_lib INTERFACE cxx_std_20)

# 4. Turn on the test runner (ctest) and read tests/CMakeLists.txt
enable_testing()
add_subdirectory(tests)