cmake_minimum_required(VERSION 3.10)
project(solver_package VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(formatter_lib STATIC formatter_lib/formatter.cpp formatter_lib/formatter.h)
target_include_directories(formatter_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/formatter_lib)

add_library(formatter_ex_lib STATIC formatter_ex_lib/formatter_ex.cpp formatter_ex_lib/formatter_ex.h)
target_include_directories(formatter_ex_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/formatter_ex_lib)
target_link_libraries(formatter_ex_lib formatter_lib)

add_executable(solver solver_application/main.cpp)
target_include_directories(solver PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/formatter_lib ${CMAKE_CURRENT_SOURCE_DIR}/formatter_ex_lib)
target_link_libraries(solver formatter_ex_lib)

install(TARGETS solver DESTINATION bin)
install(TARGETS formatter_lib formatter_ex_lib DESTINATION lib)
install(FILES formatter_lib/formatter.h formatter_ex_lib/formatter_ex.h DESTINATION include)

include(CPackConfig.cmake)
