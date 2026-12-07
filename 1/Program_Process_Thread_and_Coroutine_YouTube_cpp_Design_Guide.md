# Program, Process, Thread, and Coroutine: A `YouTube.cpp` Design Guide

中文版：[程序、进程、线程与协程：以 `YouTube.cpp` 为例](程序线程进程协程与YouTube_cpp设计说明.md)

## 1. Basic Concepts

### 1.1 Program

A program is static code and data stored on disk, such as `YouTube.cpp`. It does not execute by itself. After compilation, it can produce an executable file such as `YouTube.exe` on Windows or `YouTube` on Linux/macOS.

### 1.2 Process

When the operating system starts an executable, it creates a process. A process usually owns an independent virtual address space, code and data areas, heap, file descriptors or handles, and one or more threads.

Two launches of `YouTube` normally create two independent processes. A crash in one process usually does not directly corrupt the memory of the other process.

### 1.3 Thread

A thread is an execution unit inside a process. Threads in the same process share the heap, global variables, and opened resources, while each thread has its own call stack and execution state.

A `YouTube` process may contain a main thread, network threads, download threads, playback threads, and a logging thread. Threads can run in parallel when the hardware and runtime allow it.

#### Kernel Threads and User-Level Threads

**Kernel threads** are directly managed and scheduled by the operating-system kernel. The kernel maintains a thread control block and saves or restores registers, the program counter, and the stack pointer. Kernel threads can be preempted, scheduled on multiple CPU cores, and independently blocked. Their creation and context switching, however, involve kernel management and therefore have non-trivial overhead.

**User-level threads** are managed by a user-space library or runtime. The operating system may see only one or a few kernel threads carrying many user-level threads. A user-level thread normally maintains its own call stack, program counter, stack pointer, register context, and thread control block.

User-level scheduling can be faster and can use application-specific policies, but a blocking system call may block the underlying kernel thread. If all user-level threads share one kernel thread, they also cannot truly execute in parallel on multiple CPU cores. User-level threads may use cooperative scheduling or simulate preemption with timers.

```text
Kernel thread: scheduled by the operating-system kernel
User-level thread: scheduled by a user-space library or runtime
```

### 1.4 Coroutine

A coroutine is a lightweight execution unit that can suspend and resume. It is usually scheduled by the program or its runtime. When a coroutine reaches a network or disk wait, it can suspend and allow another coroutine to run.

Coroutines are useful for many I/O operations. Several requests can be in flight on the same thread while their network responses are pending.

Coroutines running on one thread improve concurrency, but they do not automatically provide CPU parallelism. A single thread executes only one instruction stream at a time. Coroutines normally provide cooperative switching:

```text
Coroutine A runs
    ↓ voluntarily yields
Coroutine B runs
    ↓ voluntarily yields
Coroutine C runs
```

This is concurrency, not simultaneous parallel execution. If a coroutine performs a long CPU-bound calculation without reaching a suspension point, it can block every other coroutine on that thread. CPU-bound work should use multiple threads, multiple processes, or another parallel device such as a GPU.

#### Stackless Coroutines

A stackless coroutine usually does not have a complete independent call stack. A compiler or runtime transforms it into a state machine. At a suspension point it stores the state needed for resumption, such as the current stage, required local variables, parameters, the result object, and the next resumption point.

C++20 coroutines are commonly implemented this way. They are closer to suspendable functions and do not necessarily save a complete register context.

#### Stackful Coroutines

A stackful coroutine owns its own stack. Suspending and resuming it normally involves preserving the stack pointer, program counter, some register context, and the coroutine call stack.

Stackful coroutines are therefore very close to user-level threads. Fibers are commonly stackful coroutines, while green threads are commonly user-level threads; terminology varies between libraries and languages.

#### Coroutine and User-Level Thread Comparison

```text
Stackful coroutine: task A explicitly yields, then task B runs
User-level thread: scheduler decides when to switch; switching may be cooperative or preemptive
```

| Aspect | Stackless Coroutine | Stackful Coroutine | User-Level Thread |
|---|---|---|---|
| Independent call stack | Usually no | Yes | Usually yes |
| Saved state | State machine and required variables | Stack, program position, and register context | Stack, program position, and register context |
| Scheduling | Usually cooperative | Usually cooperative | Cooperative or preemptive |
| Main abstraction | Suspendable function | Suspendable execution flow | User-space thread |
| Typical examples | C++20 coroutine, `async/await` | Fiber, stackful coroutine | Green thread, user-level thread library |

A stackful coroutine is not always exactly the same as a user-level thread, but they belong to the same implementation family. A stackful coroutine with thread-like scheduling is very close to a user-level thread; cooperative scheduling emphasizes its coroutine behavior.

## 2. Relationship Among the Four Concepts

```text
Program: static code on disk
  │
  └── becomes a process after startup
        │
        ├── Main thread
        ├── Network thread
        └── Multiple coroutines inside a thread
```

| Object | Running entity? | Memory relationship | Main scheduler | Typical purpose |
|---|---|---|---|---|
| Program | No, usually static | Code and data in a file | None | Describe functionality |
| Process | Yes | Isolated from other processes | Operating system | Isolation and independent execution |
| Thread | Yes | Shares memory within a process | Operating system | Concurrency and multi-core parallelism |
| Coroutine | Yes, but lightweight | Usually shares process and thread memory | Program or runtime | High-concurrency I/O and task switching |

## 3. How Processes, Threads, and Coroutines Evolved

These are not simple replacements for one another. They address different problems:

```text
Process: solves resource-isolation problems
    ↓
Thread: reduces process communication and concurrency costs
    ↓
Coroutine: reduces the cost of large numbers of I/O-waiting threads
```

### 3.1 Processes: Isolation at a Resource Cost

Processes provide separate virtual memory and system resources. They prevent most direct memory corruption across applications and allow the operating system to manage, restrict, restart, and schedule components independently.

The cost is higher creation and switching overhead, more complicated inter-process communication, data copying or serialization, and greater memory usage.

### 3.2 Threads: Shared Memory for Efficient Concurrency

Threads reduce the cost of creating independent execution units and make it easy to share data inside one process. They can also run truly in parallel on multiple CPU cores.

The disadvantages are data races, deadlocks, memory-visibility problems, weaker fault isolation, and increasing stack and scheduling costs as the thread count grows. Threads trade stronger sharing and lower overhead for more complicated synchronization.

### 3.3 Coroutines: Efficient I/O Concurrency Through Voluntary Suspension

With many network, disk, or database operations, threads may spend most of their time waiting. Coroutines let a small number of threads host many waiting tasks:

```text
Coroutine A: starts a network request → suspends
Coroutine B: handles another request
Coroutine C: handles another request
Response arrives → coroutine A resumes
```

Coroutines are lightweight and well suited to high-concurrency I/O. Their costs include cooperative scheduling, difficulty with blocking calls, lack of automatic CPU parallelism, and more complicated cancellation, timeout, exception, and debugging behavior.

### 3.4 Overall Comparison

| Mechanism | Main problem solved | Main advantage | Main cost |
|---|---|---|---|
| Process | Resource and fault isolation | Strong independence and clear boundaries | High creation, switching, and communication cost |
| Thread | Low-cost concurrency, sharing, and parallelism | Shared memory and true multi-core execution | Races, deadlocks, and cross-thread interference |
| Coroutine | Many concurrent I/O waits | Very lightweight high-concurrency I/O | Must yield; does not automatically provide CPU parallelism |

They are normally combined rather than used as exclusive alternatives:

```text
Process
├── CPU thread 1
│   ├── Coroutine A
│   └── Coroutine B
├── CPU thread 2
│   ├── Coroutine C
│   └── Coroutine D
└── Playback thread
```

## 4. Background: A Hypothetical `YouTube.cpp`

Suppose we implement a simplified YouTube client in C++. It uses authorized YouTube APIs or media services to display video information and play media. It should not scrape or download content in violation of service terms.

The program needs to search for videos, retrieve metadata, play media, download authorized media segments, load comments and recommendations, and store playback history and logs.

Because networking, decoding, UI responsiveness, and logging have different resource profiles, the design combines processes, threads, and coroutines:

- Use processes to isolate the controller, network, playback, and logging components;
- use threads for decoding, rendering, and CPU-bound work;
- use coroutines for high-concurrency network I/O;
- use IPC to transfer commands, media data, and state.

## 5. A Multi-Process Architecture for `YouTube.cpp`

```text
YouTube application
│
├── Controller process
│   ├── Main thread: commands and lifecycle
│   ├── UI thread: video information and playback state
│   └── IPC thread: commands and state exchange
│
├── Network process
│   ├── EventLoop thread: monitors network connections with epoll
│   ├── I/O coroutines: search, metadata, comments, recommendations
│   └── Download thread pool: authorized media segments
│
├── Playback and decoding process
│   ├── Playback thread: reads the media buffer
│   ├── Audio decoding thread
│   ├── Video decoding thread
│   └── Rendering thread: outputs frames to the window
│
├── Cache process
│   └── Local cache, temporary files, and playback progress
│
└── Logging process
    └── Receives log messages and writes them asynchronously
```

### 5.1 Inter-Process Communication

Processes cannot directly access one another's ordinary memory. Suitable mechanisms include:

| Data | Possible mechanism | Purpose |
|---|---|---|
| Play, pause, and stop commands | Unix Domain Socket or pipe | Small, reliable control messages |
| Metadata and error state | Unix Domain Socket or message queue | Structured messages |
| Large media data | Shared memory plus a ring buffer | Reduce cross-process copying |
| Logs | Pipe, Unix Domain Socket, or message queue | Centralized logging |

```text
Controller process
    │ play command
    ▼
Network process ── request and download media ──► Shared-memory buffer
                                                   │
                                                   ▼
                                           Playback process
                                                   │
                                                   ▼
                                               Audio/video output
```

More processes can improve isolation and restartability, but they also introduce IPC, copying, lifecycle, and recovery complexity. Components should be split according to security, fault, and resource boundaries rather than being split into one process per small function.

## 6. Why One Model Is Not Enough

### 6.1 Processes: Isolation and Lifecycle

In a simple deployment, `YouTube.cpp` could run as one process. In the complete design above, the controller, network, playback, cache, and logging components are separate processes. This provides clear boundaries, independent resource limits, and better fault containment, but requires IPC such as pipes, Unix Domain Sockets, or shared memory.

### 6.2 Threads: True Parallel Work

Video decoding, audio processing, rendering, and other CPU-heavy work are suitable for threads. Multiple media segments can also be processed by a thread pool. Shared buffers require mutexes, condition variables, or lock-free queues to avoid races.

### 6.3 Coroutines: High-Concurrency I/O

Search, comments, recommendations, and metadata requests spend much of their time waiting for network responses. They can be modeled as concurrent asynchronous tasks:

```text
Asynchronously fetch video information(video ID) → return metadata
Asynchronously fetch comments(video ID)          → return comments
Asynchronously fetch recommendations(video ID)   → return video list

Start all three tasks
Wait until all three tasks finish
Combine the results and update the UI
```

This is pseudocode, not a required C++ API. The implementation may use C++20 coroutines, a third-party asynchronous library, or callbacks. While one coroutine waits for network I/O, the thread can run another coroutine.

## 7. Simplified Request Flow

```text
User enters a video ID
        │
        ▼
Controller process receives the command
        │
        ▼
Network coroutine starts authorized API requests
        │
        ├── wait for video metadata
        ├── wait for comments
        └── wait for recommendations
        │
        ▼
Network process returns results
        │
        ▼
Playback process reads media data
        │
        ▼
Download workers load later segments
        │
        ▼
Decode and play
```

## 8. Design Considerations

### 8.1 Process Splitting and IPC

Splitting processes too finely creates more protocols, messages, copying, latency, monitoring, and debugging work. Split according to security, fault, and resource boundaries, not according to every function.

### 8.2 Thread Count and Synchronization

Too many threads consume stack memory and spend more time switching and waiting. This can make scheduling take longer than the work itself. Inconsistent lock ordering can cause deadlocks; long lock hold times can create contention; overly fine-grained tasks can cost more to schedule than to execute. Choose a thread-pool size based on CPU cores, I/O wait, and task type.

### 8.3 Coroutine Yielding and Task Granularity

A coroutine that performs a long calculation without `co_await`, `yield`, or another suspension point can block all other coroutines on the same thread. Blocking system calls should not run directly on an event-loop thread. CPU-bound work belongs in a worker pool. Coroutines should not be created for every tiny operation, because task creation, scheduling, state storage, and result composition also have costs.

### 8.4 Shared Data Safety

The producer-consumer relationship between download and playback must be explicit:

```text
Create a thread-safe media buffer queue

Download thread:
    acquire the buffer lock
    append a media segment
    notify the playback thread that data is available
    release the buffer lock

Playback thread:
    acquire the buffer lock
    wait if the queue is empty
    remove one media segment
    release the buffer lock
    decode and play the segment
```

### 8.5 Cancellation and Timeouts

Search, comments, and downloads should be cancellable when the user closes a video. Network requests need timeouts. Cancellation may need to cross processes, threads, and coroutines: the controller can tell the network process to stop downloading and the playback process to clear its buffer.

### 8.6 Exception Propagation

Exceptions do not automatically cross thread boundaries. Use task results, error queues, callbacks, or explicit error messages. The controller should monitor child processes and decide whether to restart, degrade, or exit when a process fails.

### 8.7 Performance and Backpressure

Network, disk, and decoding speeds may differ. If downloading is faster than decoding, the buffer can grow without limit; if decoding is faster, playback can stall. Use a buffer limit, flow control, and backpressure:

```text
Download too fast → buffer limit reached → pause or slow downloading
Decode too fast   → buffer is empty     → wait for more media data
```

### 8.8 Resource Lifetime

Release network connections, file handles, IPC channels, media buffers, decoder objects, worker threads, and coroutine tasks at the correct time. In C++, prefer RAII, smart pointers, and explicit task-cancellation mechanisms.

## 9. Summary

A reasonable `YouTube.cpp` design can use multiple processes for controller, networking, playback, decoding, and logging; threads for decoding, rendering, and CPU-bound work; a thread pool for parallel segment processing; and coroutines for high-concurrency network I/O. Mutexes, queues, IPC, cancellation tokens, task-granularity rules, thread-pool limits, buffer limits, and backpressure keep the components coordinated.

> A program is code, a process is the resource container created when code runs, a thread is an execution unit inside a process, and a coroutine is a lightweight task scheduled by the program or runtime. A practical `YouTube.cpp` can use processes for boundaries, threads for parallel work, and coroutines for efficient I/O concurrency.
