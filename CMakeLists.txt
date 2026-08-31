cmake_minimum_required(VERSION 3.10)

#//定义项目名称和使用的语言
project(TinyWebServer VERSION 1.0 LANGUAGES CXX)

#设置C++标准
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) #禁止使用编译器扩展，增强可移植性

#根据编译类型设置不同的编译选项
#Debug 模式：开启调试信息，不优化
#Release 模式：开启O2 优化，适合压测
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -g -O0 -Wall -Wextra")
else()
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O2 -DNDEBUG")
endif()

#指定源文件和头文件
set(SRC_FILES 
    main.cpp   
    webserver.cpp 
    http/http_conn.cpp 
    #threadpool.cpp 
    timer/lst_timer.cpp 
    log/log.cpp 
    #CGImysql.cpp
    config.cpp
    CGImysql/sql_connection_pool.cpp
    
)

#//生成可执行文件
add_executable(TinyWebServer ${SRC_FILES})

#//指定头文件搜索路径
target_include_directories(TinyWebServer PRIVATE 
${CMAKE_CURRENT_SOURCE_DIR}
#如果mysql头文件在其他路径，加在这里
)

#//链接所需要的外部库
target_link_libraries(TinyWebServer
    pthread
    mysqlclient
)
