cmake_minimum_required(VERSION 3.20)  # Modern CMake version
project(MyProject
    VERSION 1.0.0
    DESCRIPTION "Professional C++ Project"
    HOMEPAGE_URL "https://github.com/user/project"
    LANGUAGES CXX C  # Specify languages
)

# Semantic versioning
set(PROJECT_VERSION_MAJOR 1)
set(PROJECT_VERSION_MINOR 2)
set(PROJECT_VERSION_PATCH 0)

set(CMAKE_CXX_STANDARD 17)

add_executable(rename_cpp_project src/main.cpp)

target_include_directories(rename_cpp_project PRIVATE include)

target_link_libraries(rename_cpp_project PRIVATE pthread)

message(STATUS "Building ${PROJECT_NAME} v${PROJECT_VERSION}")
