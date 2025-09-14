cmake_minimum_required(VERSION 3.15)

project(garuna )

# 设置 C++17 标准
set(CMAKE_CXX_STANDARD 17)

# 使用 mysql_config 获取 MySQL 的编译选项
execute_process(
    COMMAND mysql_config --cflags
    OUTPUT_VARIABLE MYSQL_CFLAGS
    OUTPUT_STRIP_TRAILING_WHITESPACE
)

execute_process(
    COMMAND mysql_config --libs
    OUTPUT_VARIABLE MYSQL_LIBS
    OUTPUT_STRIP_TRAILING_WHITESPACE
)

# 将 MySQL 的编译选项传递给 CMake
include_directories(${MYSQL_CFLAGS})

# 文件位置
file(GLOB SOURCES "sources/*.cpp")
include_directories(headers)

# 创建执行文件
add_executable(garuna ${SOURCES} main.cpp)

# 链接 MySQL 客户端库
target_link_libraries(garuna ${MYSQL_LIBS})
