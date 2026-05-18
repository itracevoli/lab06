cmake_minimum_required(VERSION 3.10)
project(print)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(BUILD_EXAMPLES "Build examples" OFF)
option(BUILD_TESTS "Build tests" OFF)

file(GLOB PROJECT_SOURCES sources/*.cpp)

if(BUILD_TESTS)
  enable_testing()
  add_subdirectory(third-party/gtest)
  
  file(GLOB PROJECT_TEST_SOURCES tests/*.cpp)
  add_executable(check ${PROJECT_TEST_SOURCES} ${PROJECT_SOURCES})
  
  target_include_directories(check PRIVATE 
    ${CMAKE_CURRENT_SOURCE_DIR}/include
  )
  
  target_link_libraries(check gtest_main)
  add_test(NAME check COMMAND check)
endif()
