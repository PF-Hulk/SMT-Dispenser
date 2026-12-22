cmake_minimum_required(VERSION 3.21)
project(smt_dispenser LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(MSVC)
  add_compile_options(/W4 /WX /permissive-)
else()
  add_compile_options(-Wall -Wextra -Wpedantic -Wshadow -Werror)
endif()

add_library(dispenser_core STATIC
  src/core/dispense_math.cpp
  src/core/sequencer.cpp)
target_include_directories(dispenser_core PUBLIC src)

add_executable(dispenser_sim src/sim/main.cpp)
target_link_libraries(dispenser_sim PRIVATE dispenser_core)

# The real-hardware target goes here once the controller is chosen.
# Keep it behind this option; the Claude guard blocks commands that turn it on.
option(SMT_BUILD_HARDWARE "Build for the real machine" OFF)
if(SMT_BUILD_HARDWARE)
  message(FATAL_ERROR "No hardware target yet. See docs/open-decisions.md.")
endif()

enable_testing()
add_executable(dispenser_tests tests/test_main.cpp)
target_link_libraries(dispenser_tests PRIVATE dispenser_core)
add_test(NAME dispenser_tests COMMAND dispenser_tests)
