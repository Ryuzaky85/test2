cmake_minimum_required(VERSION 3.13)

# Pico SDK bootstrap
include(pico_sdk_import.cmake)

project(pico_keypad_led_controller C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

pico_sdk_init()

add_executable(pico_keypad_led_controller
  src/main.cpp
)

# NOTE:
# The provided source uses Arduino APIs and the Keypad library.
# For native Pico SDK builds, porting/wrapping these APIs is required.
# This repository keeps source logic unchanged per project constraints.

target_include_directories(pico_keypad_led_controller PRIVATE include)

target_link_libraries(pico_keypad_led_controller pico_stdlib)

pico_add_extra_outputs(pico_keypad_led_controller)
