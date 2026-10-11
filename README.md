## High Performance Multithreaded File Transfer Server

A Linux TCP file transfer server written in **C++17**. It uses a fixed-size **thread pool** to serve many clients concurrently and supports both **buffered I/O** and zero-copy **`sendfile()`** for downloads.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Build](https://img.shields.io/badge/Build-CMake-064F8C?logo=cmake&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-CTest-green)

---

## Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture & Flow Diagrams](#-architecture--flow-diagrams)
- [Wire Protocol](#-wire-protocol)
- [Thread Pool Design](#-thread-pool-design)
- [Transfer Modes](#-transfer-modes)
- [Project Structure](#-project-structure)
- [Build](#-build)
- [Usage](#-usage)
- [Testing & Integrity Verification](#-testing--integrity-verification)
- [Benchmarks](#-benchmarks)
- [Known Limitations](#-known-limitations)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## Overview

Instead of spawning a new thread for every connection, the server accepts clients on the main thread and pushes each connection into a **thread-safe task queue**. A fixed number of **worker threads** pull tasks from that queue and handle the transfer. This keeps resource usage bounded and avoids thread creation overhead.

**Concepts demonstrated:** TCP socket programming · POSIX/Linux APIs · thread pools · mutexes & condition variables · producer-consumer pattern · zero-copy I/O with `sendfile()` · CMake/CTest · concurrent benchmarking · SHA-256 integrity checks.

---

## Features

-  **Download** and  **upload** of files over TCP
-  **Fixed-size thread pool** with configurable worker count
-  **Thread-safe task queue** (mutex + condition variable, no busy polling)
-  **Zero-copy downloads** using Linux `sendfile()` (default)
-  **Buffered downloads** (`read()` + `send()`), selectable at runtime
-  **Large-file support** (64-bit file sizes, tested with 100 MB files)
-  **Client-side timing**: transfer time and throughput (MB/s) printed after every transfer
-  **Automated ThreadPool test** via CTest

---

## 🗺 Architecture & Flow Diagrams

### 1. System architecture

```mermaid
flowchart TD
    C1[Client 1] --> S
    C2[Client 2] --> S
    CN[Client N] --> S

    subgraph SERVER[" TCP Server (port 8080) "]
        S["Main thread<br/>accept() loop"] -->|"enqueue(handleClient)"| Q[("Task Queue<br/>mutex + condition_variable")]
        Q --> W1[Worker 1]
        Q --> W2[Worker 2]
        Q --> WN[Worker N]
    end

    W1 --> H{Command?}
    W2 --> H
    WN --> H

    H -->|DOWNLOAD| D["sendFile()"]
    H -->|UPLOAD| U["receive and write<br/>received_&lt;name&gt;"]

    D --> M{"TRANSFER_MODE"}
    M -->|"unset (default)"| Z["sendfile()<br/>zero-copy"]
    M -->|BUFFERED| B["read() + send()<br/>buffered"]

    Z --> SOCK[(TCP Socket)]
    B --> SOCK
    U --> SOCK
    SOCK --> C1
```

### 2. Request handling flow (server side)

```mermaid
flowchart TD
    A([Server starts]) --> B["Create socket<br/>SO_REUSEADDR"]
    B --> C["bind() to port 8080"]
    C --> D["listen() backlog = 10"]
    D --> E["accept() blocks until a client connects"]
    E --> F["Wrap client socket in a task<br/>threadPool.enqueue()"]
    F --> E
    F --> G["Idle worker wakes up<br/>condition_variable notify"]
    G --> H["handleClient()<br/>read command string"]
    H --> I{Command}
    I -->|UPLOAD| J["Read file name + 8-byte size<br/>Receive data in 4 KB chunks"]
    J --> K["Write to received_&lt;fileName&gt;"]
    K --> L["Send UPLOAD SUCCESS"]
    I -->|DOWNLOAD| M["Read file name"]
    M --> N{"TRANSFER_MODE ==<br/>BUFFERED ?"}
    N -->|Yes| O["Send 8-byte size<br/>then read/send 4 KB chunks"]
    N -->|No| P["Send 8-byte size<br/>then sendfile() in 1 MB chunks"]
    I -->|Other| Q["No response"]
    L --> R["close client socket"]
    O --> R
    P --> R
    Q --> R
    R --> S([Worker returns to wait for next task])
```

### 3. Download sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Server main thread
    participant Q as Task Queue
    participant W as Worker thread

    C->>M: TCP connect()
    M->>M: accept()
    M->>Q: enqueue(handleClient)
    Q->>W: wake worker (notify_one)
    C->>W: "DOWNLOAD" (8-byte length + bytes)
    C->>W: file name (8-byte length + bytes)
    W->>W: open file, fstat() for size
    W->>C: file size (8 bytes, big-endian)
    loop until all bytes sent
        W->>C: file data (sendfile or read/send)
    end
    W->>C: close()
    C->>C: write file, print time and MB/s
```

### 4. Upload sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Worker thread

    C->>W: "UPLOAD" (8-byte length + bytes)
    C->>W: file name (8-byte length + bytes)
    C->>W: file size (8 bytes, big-endian)
    loop until all bytes received
        C->>W: file data (4 KB chunks)
        W->>W: write to received_fileName
    end
    W->>C: "UPLOAD SUCCESS"
    C->>C: print time and MB/s
```

### 5. Thread pool worker lifecycle

```mermaid
stateDiagram-v2
    [*] --> Waiting: worker created
    Waiting --> Waiting: queue empty, condition.wait()
    Waiting --> Dequeue: task available (notify)
    Dequeue --> Running: lock, pop task, unlock
    Running --> Waiting: task finished
    Waiting --> [*]: stop flag set and queue empty
```

---

## Wire Protocol

All integers are **64-bit, big-endian** (network byte order, via `htobe64` / `be64toh`). Strings are **length-prefixed**.

```text
String  =  [ 8-byte length ][ N bytes of data ]
```

| Operation  | Client → Server                                                              | Server → Client                    |
| ---------- | ---------------------------------------------------------------------------- | ---------------------------------- |
| `DOWNLOAD` | `String("DOWNLOAD")` · `String(fileName)`                                    | `8-byte fileSize` · raw file bytes |
| `UPLOAD`   | `String("UPLOAD")` · `String(fileName)` · `8-byte fileSize` · raw file bytes | `"UPLOAD SUCCESS"` (plain text)    |

Each connection handles **one request**, then the server closes the socket.

---

## 🧵 Thread Pool Design

The `ThreadPool` class consists of:

- a `vector<thread>` of workers created once at startup
- a `queue<function<void()>>` of pending tasks
- a `mutex` protecting the queue
- a `condition_variable` that wakes workers when work arrives
- a `stop` flag used for clean shutdown

**Producer:** the `accept()` loop calls `enqueue()`, which pushes a task under the lock and calls `notify_one()`.

**Consumers:** each worker waits on the condition variable, pops a task, releases the lock, and *then* runs the task, so the lock is never held during a file transfer.

**Shutdown:** the destructor sets `stop`, calls `notify_all()`, and joins every worker. Workers drain remaining tasks before exiting.

---

## Transfer Modes

Download mode is selected at runtime with the `TRANSFER_MODE` environment variable on the **server**.

| Mode                      | How to select               | Data path                                                  |
| ------------------------- | --------------------------- | ---------------------------------------------------------- |
| **Zero-copy** *(default)* | leave `TRANSFER_MODE` unset | Disk → kernel → socket via `sendfile()` (1 MB chunks)      |
| **Buffered**              | `TRANSFER_MODE=BUFFERED`    | Disk → user buffer (`read`) → socket (`send`), 4 KB chunks |

```mermaid
flowchart LR
    subgraph Buffered
        direction LR
        D1[(Disk)] -->|read| U1[User-space buffer] -->|send| S1[(Socket)]
    end
    subgraph ZeroCopy["Zero-copy (sendfile)"]
        direction LR
        D2[(Disk)] -->|"sendfile() in kernel"| S2[(Socket)]
    end
```

`sendfile()` lets the kernel move data straight from the file descriptor to the socket, avoiding an extra copy through user space.

---

## Project Structure

```text
High_performance_multithreaded_file_transfer_server/
├── CMakeLists.txt
├── README.md
├── sample.txt                  # small file for quick upload tests
├── docs/
│   └── benchmarks/
│       └── results.csv         # concurrent transfer benchmark data
├── include/
│   ├── TCPClient.h
│   ├── TCPServer.h
│   └── ThreadPool.h
├── src/
│   ├── TCPClient.cpp           # client: connect, upload, download, timing
│   ├── TCPServer.cpp           # server: socket setup, accept loop, transfers
│   ├── ThreadPool.cpp          # worker threads + task queue
│   ├── main.cpp                # client entry point
│   └── server_main.cpp         # server entry point
└── tests/
    └── test_threadpool.cpp     # CTest unit test
```

| Component         | Responsibility                                                         |
| ----------------- | ---------------------------------------------------------------------- |
| `TCPServer`       | Listening socket, accept loop, command handling, send/receive of files |
| `TCPClient`       | Connects to the server, uploads or downloads files, reports throughput |
| `ThreadPool`      | Fixed worker threads, thread-safe task queue                           |
| `server_main.cpp` | Parses thread count, starts the server on port 8080                    |
| `main.cpp`        | Parses `upload` / `download` commands                                  |

---

## Build

**Requirements:** Linux, a C++17 compiler (GCC / Clang), CMake ≥ 3.16, pthread support. Works well in GitHub Codespaces.

```bash
git clone https://github.com/Prag-git-cmd/High_performance_multithreaded_file_transfer_server.git
cd High_performance_multithreaded_file_transfer_server

mkdir -p build && cd build
cmake ..
cmake --build .
```

This produces three executables: `server`, `client`, and `test_threadpool`.

---

##  Usage

### Start the server

From the `build` directory:

```bash
./server          # default: 3 worker threads
./server 8        # custom: 8 worker threads
```

```text
Starting server with 3 worker threads
Socket created successfully
Socket bound to port 8080
Server is listening...
```

Choose the download mode:

```bash
./server 4                          # zero-copy sendfile() (default)
TRANSFER_MODE=BUFFERED ./server 4   # buffered read()/send()
```

### Use the client

```bash
# Download a file from the server
./client download <remote_file> <output_file>

# Upload a file to the server
./client upload <file>
```

Examples:

```bash
./client download ../large_file.bin downloaded_test.bin
./client upload ../sample.txt
```

```text
Connected to server
Downloaded 104857600 bytes
Transfer time: 0.806 seconds
Throughput: 124.069 MB/s
```

>  Uploaded files are saved on the server as `received_<fileName>` in the server's working directory. Download paths are resolved relative to the server's working directory.

### Generate a large test file

```bash
dd if=/dev/urandom of=large_file.bin bs=1M count=100
```

---

##  Testing & Integrity Verification

### Unit test

```bash
cd build
ctest --output-on-failure
```

`ThreadPoolTest` enqueues 100 tasks onto a 4-thread pool and verifies that every task completed once the pool is destroyed.

```text
1/1 Test #1: ThreadPoolTest ............ Passed
100% tests passed, 0 tests failed out of 1
```

### File integrity

Transferred files were verified against the originals:

```bash
sha256sum large_file.bin downloaded_test.bin
cmp large_file.bin downloaded_test.bin
```

Identical hashes and a silent `cmp` confirm a bit-for-bit match.

### Concurrent clients

Run several downloads in parallel to see the pool at work:

```bash
for i in 1 2 3 4; do
  ./client download ../large_file.bin downloaded_$i.bin &
done
wait
```

---

##  Benchmarks

Results are stored in [`docs/benchmarks/results.csv`](docs/benchmarks/results.csv). Each client downloads the same 100 MB file.

| Clients | Total Data (MB) | Total Time (s) | Aggregate Throughput (MB/s) |
| ------: | --------------: | -------------: | --------------------------: |
|       1 |             100 |          0.760 |                      131.58 |
|       3 |             300 |          1.980 |                      151.52 |
|       4 |             400 |          1.641 |                      243.75 |
|       5 |             500 |          4.120 |                      121.36 |
|       8 |             800 |          4.085 |                      195.84 |

> Numbers depend on the environment (CPU, disk, container limits, background load, worker-thread count) and are meant to illustrate concurrent behavior, not to serve as absolute performance claims.

---

##  Known Limitations

This is a learning / portfolio project. Current limitations:

- Server port (`8080`) and client target (`127.0.0.1:8080`) are **hardcoded**
- **No authentication or encryption** (plain TCP)
- **No file name sanitization**: paths from clients are used as-is, so don't expose the server to untrusted networks
- Uploads always use **buffered I/O** (`sendfile()` applies to downloads only)
- One request per connection; no resume, retry, or timeout handling
- The server runs an infinite `accept()` loop with **no graceful shutdown** or signal handling
- Integrity checking (SHA-256) is done manually, not as part of the protocol

---

##  Future Improvements

- [ ] Configurable port, host, and file directory via CLI flags
- [ ] Path sanitization and a dedicated storage directory
- [ ] Graceful shutdown with signal handling
- [ ] Built-in checksum verification in the protocol
- [ ] Connection timeouts and transfer resume
- [ ] Structured logging and per-client metrics
- [ ] `epoll`-based event loop
- [ ] TLS-secured transfers
- [ ] Automated benchmark script
- [ ] Integration tests for upload/download round trips

---

##  Author

**SIDHESWAR SAHOO**
Embedded Linux / C++ Software Engineering

---

## License

Intended for systems programming, learning, experimentation, and portfolio use. Add a `LICENSE` file (e.g. [MIT](https://choosealicense.com/licenses/mit/)) if you want to define reuse terms.