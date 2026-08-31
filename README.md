# TinyWebServer  

Linux下用C++实现的基于epoll的高性能Web服务器，经webbench压力测试可以实现数万的QPS

**功能**
 使用**线程池 与epoll实现多线程的Reactor高并发模型**
 使用**状态机**解析HTTP请求报文，支持解析GET和POST请求
 访问服务器数据库实现web端用户**注册、登录**功能，可请求服务器的**图片和视频**文件
 实现**同步/异步日志系统**
 经webbench 压力测试可实现**上万的QPS**  


## 目录
[#环境][#个性化运行][#压力测试]
## 环境
**·** Linux
**·** MySql

## 个性化运行
```C++
./WebServer  [-p port] [-l LOGWrite] [-m TRIGMode] [-o OPT_LINGER] [-s sql_num] [-t thread_num] [-c close_log] [-a actor_model]  
```
*参数含义:*
-p，自定义端口号
	* 默认9006
-l, 日志写入方式，默认同步写入
    0，同步写入
    1，异步写入
-c，关闭日志，默认打开
    0，打开日志
    1，关闭日志
-t，线程数量
    默认为8
-m，listenfd和connfd的模式组合，默认使用LT + LT
	* 0，表示使用LT + LT
	* 1，表示使用LT + ET
    * 2，表示使用ET + LT
    * 3，表示使用ET + ET
## 压力测试
 ./webbench -c 并发客户端数 -t 测试时间(s) 服务器URL
 
 压力测试结果（Webbench，500并发，30s，关闭日志） 

| epoll模式	| 模型 | QPS (pages/min) | 吞吐量 | 成功率 |
| :---: | :---: | :---: | :---: | :---: |
| ET+LT | Proactor | 153万 | 2.86 MB/s | 100% |
| ET+ET | Proactor | 152万 | 2.83 MB/s | 100% |
| LT+LT | Proactor | 151万 | 2.82 MB/s | 100% |
| ET+ET | Reactor | 59万 | 1.10 MB/s | 100% |
