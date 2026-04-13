cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME F4_FreeRTOS_4_13)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
#向目标（可执行文件）添加需要编译的源文件（.c、.s、.cpp）
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/tasks.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/queue.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/list.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/timers.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/event_groups.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Core/stream_buffer.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Port/port.c
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Port/heap_4.c
)

# Add include paths
# 添加头文件搜索路径（相当于 Keil 中的 “Include Paths”）
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_include
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS_Port   # 如果 port.c 依赖内部头文件
)

# Add project symbols (macros)
#添加预处理器宏定义（相当于 Keil 中 Define 栏的 -D 选项）
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols
)

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)
