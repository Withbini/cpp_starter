cmake_minimum_required(VERSION 3.20)

project(myapp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE MYAPP_SOURCES
    CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
)

add_executable(myapp
    ${MYAPP_SOURCES}
)

target_compile_options(myapp PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)