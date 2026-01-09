# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(gateway)

target_include_directories(app PRIVATE include ${CMAKE_CURRENT_BINARY_DIR})

target_sources(app PRIVATE
  src/block.c
  src/bt/connect.c
  src/bt/cert.c
  src/bt/downlink.c
  src/bt/scan.c
  src/bt/uplink.c
  src/cert.c
  src/downlink.c
  src/fatal_error.c
  src/uplink.c
  src/main.c
  git_describe.h
)

find_package(Git)
execute_process(
    COMMAND ${GIT_EXECUTABLE} describe --always --dirty
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    OUTPUT_VARIABLE GIT_DESCRIBE_OUT
    OUTPUT_STRIP_TRAILING_WHITESPACE
    ERROR_QUIET
)
if(NOT GIT_DESCRIBE_OUT)
  set(GIT_DESCRIBE_OUT "unknown")
endif()

file(WRITE ${CMAKE_CURRENT_BINARY_DIR}/git_describe.h
"#define GIT_DESCRIBE \"${GIT_DESCRIBE_OUT}\"\n"
)

generate_inc_file_for_target(app
  src/server.der
  ${ZEPHYR_BINARY_DIR}/include/generated/server.der.inc)
