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