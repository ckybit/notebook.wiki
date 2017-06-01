* a demo 
```
cmake_minimum_required(VERSION 2.8)
project(optflow)

#find_package(OpenCV REQUIRED)
set(OpenCV_DIR "/home/users/keyu.chen/opencv/share/OpenCV")
set(HOBOT_LIBS "/home/users/keyu.chen/my_optflow/hobot_track/lib/libhobot_track.a")
find_package(OpenCV REQUIRED)
message(STATUS "OpenCV library status:")
message(STATUS "    version: ${OpenCV_VERSION}")
message(STATUS "    libraries: ${OpenCV_LIBS}")
message(STATUS "    include path: ${OpenCV_INCLUDE_DIRS}")

#add opencv headers location to the include paths
include_directories(${OpenCV_INCLUDE_DIRS})

link_directories("/home/users/keyu.chen/my_optflow/hobot_track/lib")
link_libraries("/home/users/keyu.chen/my_optflow/hobot_track/lib/libhobot_track.a")
include_directories("/home/users/keyu.chen/my_optflow/hobot_track/include") 

if(NOT WIN32)
ADD_DEFINITIONS("-std=c++0x -O3")
endif(NOT WIN32)


FILE(GLOB_RECURSE sourcefiles "src/*.cpp" "src/*.hpp")
#FILE(GLOB_RECURSE sourcefiles "src/main.cpp")

add_executable(optflow ${sourcefiles} )
#link optflow project with opencv libraries
target_link_libraries(optflow ${OpenCV_LIBS}) 
#link optflow project with hobot libraries
#target_link_libraries(optflow "/home/users/keyu.chen/my_optflow/hobot_track/lib/libhobot_track.a")
target_link_libraries(optflow libhobot_track.a)
#target_link_libraries(optflow ${HOBOT_LIBS})
```

* 调用openmp
```
FIND_PACKAGE( OpenMP REQUIRED)  
if(OPENMP_FOUND)  
message("OPENMP FOUND")  
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${OpenMP_C_FLAGS}")  
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${OpenMP_CXX_FLAGS}")  
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} ${OpenMP_EXE_LINKER_FLAGS}")  
endif()  
```