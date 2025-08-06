cmake_minimum_required(VERSION 3.25)

project(glad)

if(CMAKE_PROJECT_NAME STREQUAL PROJECT_NAME)
  set_property(GLOBAL PROPERTY USE_FOLDERS ON)

  set(CMAKE_CXX_STANDARD 17)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
  set(CMAKE_CXX_EXTENSIONS OFF)

  option(BUILD_SHARED_LIBS "Use shared libraries" OFF)

endif()

find_package(OpenGL REQUIRED)

add_library(glad "src/glad.c")

target_include_directories(
  glad PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
              $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
target_link_libraries(glad PUBLIC OpenGL::GL)

add_library(glad::glad ALIAS glad)