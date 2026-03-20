cmake_minimum_required(VERSION 3.30)
project(MultiFileIDE)

set(CMAKE_CXX_STANDARD 20)

add_executable(MultiFileIDE
    main.cpp
    Book.cpp
    Page.cpp
)
