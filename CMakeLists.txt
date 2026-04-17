cmake_minimum_required(VERSION 3.10)

project(MyFirstGame)

set(CMAKE_CXX_STANDARD 17)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
find_package(GLEW REQUIRED)

add_executable(game main.cpp)

target_link_libraries(game OpenGL::GL glfw GLEW::GLEW)
