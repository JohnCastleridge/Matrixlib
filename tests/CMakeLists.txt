include(FetchContent)

# 1. Automatically download Catch2 (a C++ testing framework, similar to pytest)
FetchContent_Declare(
    Catch2
    GIT_REPOSITORY https://github.com/catchorg/Catch2.git
    GIT_TAG        v3.7.1
)
FetchContent_MakeAvailable(Catch2)

# 2. Build one test executable from your test .cpp files
add_executable(matrix_tests
    test_core.cpp
    # Add new test files here as you create them, e.g.:
    # test_arithmetic.cpp
)

# 3. Connect your library and Catch2 to the test executable
target_link_libraries(matrix_tests PRIVATE
    matrix_lib
    Catch2::Catch2WithMain
)

# 4. Turn on strict compiler warnings to catch subtle bugs early
if(MSVC)
    target_compile_options(matrix_tests PRIVATE /W4)
else()
    target_compile_options(matrix_tests PRIVATE -Wall -Wextra -Wpedantic)
endif()

# 5. Let ctest automatically discover every TEST_CASE you write
include(Catch)
catch_discover_tests(matrix_tests)