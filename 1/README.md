# Thread Learn

这是一个用于学习程序、进程、线程、用户级线程、系统级线程和协程的笔记项目。

文档以一个假想的 `YouTube.cpp` 客户端为例，介绍如何组合使用多进程、线程、协程、`epoll` 和进程间通信。

## 文档入口

- [中文版：程序、进程、线程与协程：以 `YouTube.cpp` 为例](程序线程进程协程与YouTube_cpp设计说明.md)
- [English: Program, Process, Thread, and Coroutine: A `YouTube.cpp` Design Guide](Program_Process_Thread_and_Coroutine_YouTube_cpp_Design_Guide.md)

## 主要内容

- 程序、进程、线程和协程的基本概念；
- 系统级线程与用户级线程的区别；
- 无栈协程、有栈协程与用户级线程的关系；
- 进程、线程和协程各自解决的问题及引入的代价；
- `epoll`、事件循环和 I/O 多路复用；
- `YouTube.cpp` 的多进程架构示例；
- 进程间通信、线程同步、任务取消和超时；
- 协程让出、任务粒度、性能、背压和资源生命周期。

## `YouTube.cpp` 架构示例

```text
YouTube 应用
├── 主控进程
├── 网络进程
│   ├── epoll 事件循环
│   ├── I/O 协程
│   └── 下载线程池
├── 播放与解码进程
├── 缓存进程
└── 日志进程
```

该架构只是学习示例。实际项目应根据安全边界、故障隔离、性能需求和实现复杂度决定进程、线程和协程的拆分粒度，并使用符合授权的 YouTube API 或媒体服务。
