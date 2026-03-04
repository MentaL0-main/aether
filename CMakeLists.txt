cmake_minimum_required(VERSION 3.20)
project(Aether VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

find_package(OpenSSL REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBUV REQUIRED libuv)

find_path(JSON_INCLUDE_DIR nlohmann/json.hpp)

file(GLOB_RECURSE SOURCES "src/*.cpp")
include_directories(include ${LIBUV_INCLUDE_DIRS} ${JSON_INCLUDE_DIR})

add_executable(${PROJECT_NAME} ${SOURCES})

target_link_libraries(${PROJECT_NAME} 
    PRIVATE 
    ${LIBUV_LIBRARIES}
    OpenSSL::SSL 
    OpenSSL::Crypto
    pthread
)

message(STATUS "Aether: System libraries found and linked.")
