# Python Multiprocessing

Understanding how to create and manage multiple processes in Python, communicate between them, share data, and distribute work across CPU cores.

## Understanding Multiprocessing

### What is Multiprocessing?

**Multiprocessing** is a technique where a program uses multiple processes to execute tasks concurrently and potentially in parallel.

Each process has:
- Its own virtual address space.
- Its own Python interpreter.
- Its own main thread.
- Its own process resources.

Unlike threads, processes normally have isolated memory.

### Why Use Multiprocessing?

In conventional GIL-enabled CPython, the **Global Interpreter Lock (GIL)** normally prevents multiple threads from executing Python bytecode simultaneously within one interpreter.

Multiprocessing gets around this because each process has its own interpreter and GIL.

This allows separate processes to execute Python code in parallel on different CPU cores.

Useful for CPU-bound workloads:
- Mathematical calculations.
- Image processing.
- Data transformations.
- Large computational workloads.

### Threading vs. Multiprocessing

| Threading | Multiprocessing |
|---|---|
| Multiple threads in one process. | Multiple independent processes. |
| Shared process memory. | Separate virtual address spaces by default. |
| Communication through shared objects. | Communication usually requires IPC. |
| Lower creation overhead. | Higher creation overhead. |
| Useful for I/O-bound tasks. | Often useful for CPU-bound tasks. |
| GIL limits parallel Python execution in conventional CPython. | Separate processes can execute Python code in parallel. |

## Creating and Managing Processes

Python provides the built-in `multiprocessing` module.

Its API is deliberately similar to the `threading` module.

### Creating a Process

```python
import multiprocessing
import os

def worker(name):
    print(f"{name}, PID: {os.getpid()}")

if __name__ == "__main__":

    process = multiprocessing.Process(
        target=worker,
        args=("Worker A",)
    )

    process.start()
    process.join()

    print("Process finished")
```

### Understanding the Code

| Code | Purpose |
|---|---|
| `multiprocessing.Process()` | Creates a process object. |
| `target=worker` | Specifies the function the process executes. |
| `args=("Worker A",)` | Passes arguments to the function. |
| `start()` | Starts the new process. |
| `join()` | Waits for the process to finish. |
| `os.getpid()` | Returns the current process ID. |

### Why Is `if __name__ == "__main__":` Important?

This is particularly important when using the `spawn` start method.

When Python starts a child process using `spawn`, it starts a fresh Python interpreter and imports the main module.

Without the guard, the child could execute the code that creates processes again, potentially creating an endless chain of processes.

The guard ensures that process creation happens only in the main program.

**Important:** Put worker functions at module level rather than defining them inside another function. This makes them accessible to child processes.

### Important Process Attributes and Methods

| Attribute / Method | Purpose |
|---|---|
| `pid` | Process ID. |
| `name` | Process name. |
| `exitcode` | Process exit status. |
| `start()` | Starts the process. |
| `join()` | Waits for the process to finish. |
| `is_alive()` | Checks whether the process is running. |
| `terminate()` | Requests process termination. |
| `kill()` | Forcefully terminates the process where supported. |

**Remember:** A `Process` object represents an independent OS process, not another thread inside your existing process.

## Process Start Methods

Python supports different ways of creating child processes. These are called **start methods**.

### Spawn

`spawn` starts a fresh Python interpreter process.

The child process receives the resources needed to execute its assigned work rather than simply inheriting the entire parent's execution environment.

Characteristics:
- Starts a fresh interpreter.
- Has relatively high startup overhead.
- Requires the main-module guard.
- Functions and arguments generally need to be pickleable.

### Fork

`fork` creates a child process by duplicating the parent process.

The child initially inherits the parent's memory and resources.

However, memory is generally managed through **copy-on-write**:

- Parent and child initially share physical memory pages.
- When either modifies a page, a separate copy is created when necessary.

Characteristics:
- Usually faster to start.
- Available on POSIX systems.
- Can be problematic when the parent already has multiple threads.

### Forkserver

`forkserver` uses a separate server process to create child processes.

Instead of directly forking the potentially multithreaded application process, the application asks the server to create children.

Characteristics:
- Uses a dedicated server process.
- Avoids directly forking the application process.
- Available on supported POSIX systems.

### Comparison

| Method | How It Works | Main Characteristic |
|---|---|---|
| `spawn` | Starts a fresh interpreter. | Safer isolation, slower startup. |
| `fork` | Duplicates the parent process. | Faster startup, inherited resources. |
| `forkserver` | A server creates child processes. | Avoids directly forking the application process. |

**Important:** Default start methods depend on the operating system and Python version. Choose explicitly when your application needs predictable behavior.

### Selecting a Start Method

```python
import multiprocessing as mp

if __name__ == "__main__":
    ctx = mp.get_context("spawn")

    process = ctx.Process(
        target=worker
    )

    process.start()
    process.join()
```

Using `get_context()` allows you to choose a start method without changing the global multiprocessing configuration.

You can inspect the active method:

```python
import multiprocessing as mp

print(mp.get_start_method())
```

## Serialization and Pickling

Processes have separate memory, so passing an ordinary Python object to another process is not the same as sharing a reference between threads.

Python often needs to serialize objects when transferring them between processes.

### Serialization

**Serialization** is the process of converting an object into a format that can be stored or transferred.

### Pickling

**Pickling** is Python's built-in serialization mechanism.

It converts supported Python objects into a byte representation.

**Unpickling** reconstructs the Python object from those bytes.

```python
import pickle

data = {
    "name": "Alice",
    "age": 25
}

serialized = pickle.dumps(data)

print(serialized)

original = pickle.loads(serialized)

print(original)
```

Conceptually:

```text
Python Object
      |
      v
   Pickling
      |
      v
  Bytes / Data
      |
      v
Transfer to another process
      |
      v
  Unpickling
      |
      v
Python Object
```

### Why Is Pickling Important?

When using multiprocessing:
- Process arguments may need to be pickled.
- Queue messages are serialized.
- Pipe messages are serialized.
- Process pool tasks and results must be transferable.

### What Can Be Pickled?

Many standard Python objects can be pickled, including:
- Integers and strings.
- Lists and dictionaries.
- Tuples.
- Many custom objects.

Common limitations:
- Lambda functions.
- Nested/local functions.
- Open file objects.
- Some database connections and other system resources.

**Important:** A function used as a process target should generally be defined at the top level of an importable Python module.

This is particularly important when using `spawn`.

## Inter-Process Communication (IPC)

**IPC (Inter-Process Communication)** refers to mechanisms that allow separate processes to exchange data or coordinate their activities.

Because processes normally have isolated memory, they need explicit communication mechanisms.

Python provides several.

### Queue (`multiprocessing.Queue`)

A **Queue** allows processes to exchange messages using a FIFO (First In, First Out) structure.

The first item added is the first item retrieved.

Example:

```python
import multiprocessing as mp

def worker(q):
    q.put("Hello from child process")

if __name__ == "__main__":
    q = mp.Queue()

    process = mp.Process(
        target=worker,
        args=(q,)
    )

    process.start()

    message = q.get()

    process.join()

    print(message)
```

Output:

```text
Hello from child process
```

Important methods:

| Method | Purpose |
|---|---|
| `put()` | Adds an item to the queue. |
| `get()` | Retrieves an item; waits if empty. |
| `empty()` | Checks whether the queue appears empty. |
| `qsize()` | Returns an approximate queue size where supported. |

Unlike `queue.Queue`, which is intended for communication between threads, `multiprocessing.Queue` is designed for communication between processes.

Objects placed in a multiprocessing queue are serialized before transfer.

### Pipe (`multiprocessing.Pipe`)

A **Pipe** provides a direct communication channel between two processes.

It creates two connection endpoints.

```text
Process A                 Process B
    |                         |
    v                         v
Parent endpoint <--------> Child endpoint
```

Example:

```python
import multiprocessing as mp

def worker(connection):
    connection.send("Hello from child")
    connection.close()

if __name__ == "__main__":
    parent_conn, child_conn = mp.Pipe()

    process = mp.Process(
        target=worker,
        args=(child_conn,)
    )

    process.start()

    message = parent_conn.recv()

    process.join()

    print(message)

    parent_conn.close()
```

Important methods:

| Method | Purpose |
|---|---|
| `send()` | Sends an object. |
| `recv()` | Receives an object. |
| `close()` | Closes the connection endpoint. |

A Pipe is useful for direct communication between two processes.

### Queue vs. Pipe

| Queue | Pipe |
|---|---|
| Queue-based communication. | Direct communication between endpoints. |
| Useful for multiple producers and consumers. | Useful for communication between two processes. |
| FIFO structure. | Sends and receives messages through connections. |

### Manager (`multiprocessing.Manager`)

A **Manager** creates a separate manager server process that owns Python objects and allows other processes to access them through proxy objects.

For example, multiple processes can work with a manager-managed dictionary or list.

```python
import multiprocessing as mp

def worker(shared_dict):
    shared_dict["message"] = "Hello"

if __name__ == "__main__":
    with mp.Manager() as manager:

        shared_dict = manager.dict()

        process = mp.Process(
            target=worker,
            args=(shared_dict,)
        )

        process.start()
        process.join()

        print(shared_dict)
```

Output:

```text
{'message': 'Hello'}
```

A proxy object forwards operations to the manager process.

**Important:** Managers are flexible, but slower than direct shared memory because operations involve communication with the manager server.

## Shared Memory Between Processes

Although processes normally have isolated memory, Python also provides ways to deliberately share memory.

This is useful when processes need to work with the same data without constantly sending copies through queues or pipes.

### Value (`multiprocessing.Value`)

`multiprocessing.Value` creates a shared value that multiple processes can access.

Example:

```python
import multiprocessing as mp

def worker(counter):
    with counter.get_lock():
        counter.value += 1

if __name__ == "__main__":

    counter = mp.Value("i", 0)

    processes = [
        mp.Process(target=worker, args=(counter,))
        for _ in range(5)
    ]

    for process in processes:
        process.start()

    for process in processes:
        process.join()

    print(counter.value)  # 5
```

### Understanding the Code

```python
counter = mp.Value("i", 0)
```

- `Value()` creates a shared value.
- `"i"` specifies a signed integer type.
- `0` is its initial value.

```python
with counter.get_lock():
    counter.value += 1
```

The shared value has an associated lock by default.

We use it to protect the complete read-modify-write operation.

### Array (`multiprocessing.Array`)

`multiprocessing.Array` creates an array stored in shared memory.

Example:

```python
import multiprocessing as mp

if __name__ == "__main__":

    numbers = mp.Array("i", [1, 2, 3, 4])

    print(numbers[:])
```

Output:

```text
[1, 2, 3, 4]
```

Multiple processes can access and modify the shared array.

### Shared Memory vs. Message Passing

| Shared Memory | Message Passing |
|---|---|
| Processes access the same memory region. | Processes exchange messages. |
| Useful for larger shared datasets. | Useful for sending tasks and results. |
| Requires synchronization. | Communication mechanisms manage the transfer. |
| Can be efficient for large data. | Often involves serialization and copying. |

**Important:** Shared memory does not automatically make concurrent access safe. You still need synchronization when multiple processes modify the same data.

Python also provides `multiprocessing.shared_memory` for creating and accessing named shared-memory blocks.

## Synchronization Between Processes

The synchronization concepts from Module 3 also apply to multiprocessing.

Python provides process-compatible synchronization mechanisms.

Examples include:
- `multiprocessing.Lock`
- `multiprocessing.RLock`
- `multiprocessing.Semaphore`
- `multiprocessing.Event`
- `multiprocessing.Condition`
- `multiprocessing.Barrier`

The purpose is similar to threading, but these mechanisms coordinate separate processes rather than only threads inside one process.

### Example

```python
import multiprocessing as mp

def worker(lock, number):
    with lock:
        print(f"Process {number} is using the resource")

if __name__ == "__main__":

    lock = mp.Lock()

    processes = [
        mp.Process(
            target=worker,
            args=(lock, i)
        )
        for i in range(3)
    ]

    for process in processes:
        process.start()

    for process in processes:
        process.join()
```

**Remember:** Shared data needs synchronization whether it is shared between threads or processes.

## Process Pools

Creating a new process for every small task can be expensive.

A **process pool** maintains a collection of reusable worker processes.

Instead of manually creating processes, you submit tasks to the pool.

Python offers two common APIs:
- `multiprocessing.Pool`
- `concurrent.futures.ProcessPoolExecutor`

### `multiprocessing.Pool`

Example:

```python
import multiprocessing as mp

def calculate_square(number):
    return number ** 2

if __name__ == "__main__":

    with mp.Pool(processes=4) as pool:

        results = pool.map(
            calculate_square,
            [1, 2, 3, 4, 5]
        )

    print(results)
```

Output:

```text
[1, 4, 9, 16, 25]
```

### Important Methods

| Method | Purpose |
|---|---|
| `map()` | Applies a function to multiple inputs and collects results in input order. |
| `starmap()` | Like `map()`, but unpacks each input as arguments. |
| `apply()` | Executes one function call and waits for its result. |
| `apply_async()` | Submits a task asynchronously and returns an AsyncResult. |
| `close()` | Prevents new tasks from being submitted. |
| `join()` | Waits for worker processes to finish. |

Using `with` manages the pool's lifecycle. For manual lifecycle management, use `close()` followed by `join()` when you want to finish submitted work gracefully.

## ProcessPoolExecutor and Futures

`ProcessPoolExecutor` provides a higher-level interface for managing process pools.

It belongs to the `concurrent.futures` module, which we previously encountered with `ThreadPoolExecutor`.

The two APIs work similarly, but use different execution models.

### Example

```python
from concurrent.futures import ProcessPoolExecutor

def calculate_square(number):
    return number ** 2

if __name__ == "__main__":

    with ProcessPoolExecutor(max_workers=4) as executor:

        futures = [
            executor.submit(calculate_square, i)
            for i in range(5)
        ]

        for future in futures:
            print(future.result())
```

### How It Works

1. `ProcessPoolExecutor(max_workers=4)` creates a pool with up to four worker processes.
2. `submit()` sends a task to the pool.
3. A worker process executes the function.
4. `submit()` returns a Future.
5. `future.result()` retrieves the result, waiting if necessary.
6. Exiting the `with` block shuts down the executor and waits for submitted tasks to finish.

### What Is a Future?

A **Future** represents the result of an operation that hasn't necessarily finished yet.

It allows you to check whether the task has completed and retrieve its result later.

### Important Methods

| Method | Purpose |
|---|---|
| `submit()` | Submits one task and returns a Future. |
| `map()` | Applies a function to multiple inputs. |
| `result()` | Retrieves the result, waiting if necessary. |
| `done()` | Checks whether a task has finished. |
| `cancel()` | Attempts to cancel a task that hasn't started. |
| `shutdown()` | Shuts down the executor. |

### Pool vs. ProcessPoolExecutor

| multiprocessing.Pool | ProcessPoolExecutor |
|---|---|
| Lower-level pool API. | Higher-level executor API. |
| Uses methods such as `map()` and `apply_async()`. | Uses `submit()`, `map()` and Futures. |
| Returns AsyncResult for asynchronous calls. | Returns Future objects. |

**Remember:** `ProcessPoolExecutor` is often convenient because its interface is similar to `ThreadPoolExecutor`.

## Serialization and Process Overhead

Multiprocessing has costs that need to be considered.

### Process Startup Overhead

Creating a process requires resources:
- OS process creation.
- Python interpreter initialization, depending on start method.
- Memory allocation.
- Importing required modules.

This can be much more expensive than creating a thread.

### Data Transfer Overhead

When sending data between processes:
1. Data may need to be pickled.
2. The serialized data is transferred.
3. The receiving process reconstructs the object.

This consumes time and resources.

### Communication Overhead

IPC also introduces overhead.

For example, sending a very large dataset through a queue repeatedly can become expensive.

### Why Does This Matter?

**Situation A:**

You need to calculate the square of a single number.

Creating multiple processes may take longer than simply performing the calculation.

**Situation B:**

You need to process millions of records using CPU-intensive calculations.

Splitting the work across multiple processes may provide significant performance improvements.

### Key Concept

**Parallelism introduces overhead.** The performance gained from executing work simultaneously must outweigh the cost of creating processes, communicating data, and coordinating execution.

## Key Takeaways

1. Multiprocessing uses multiple independent OS processes.
2. Each process has its own virtual address space and Python interpreter.
3. Processes can execute Python code in parallel across CPU cores.
4. `multiprocessing.Process` creates and manages individual processes.
5. Always use the `if __name__ == "__main__":` guard for portable process creation.
6. `spawn`, `fork`, and `forkserver` are different process start methods.
7. Pickling serializes Python objects so they can be transferred between processes.
8. IPC allows processes to exchange data and coordinate work.
9. `Queue` and `Pipe` provide message-based communication.
10. `Manager` provides shared Python objects through proxy objects.
11. `Value` and `Array` provide shared memory.
12. Shared memory still requires synchronization.
13. Process pools reuse worker processes.
14. `ProcessPoolExecutor` provides a high-level interface using Futures.
15. Process creation and communication introduce overhead.
16. Multiprocessing is particularly useful for CPU-bound workloads.

## Threading vs. Multiprocessing — Final Comparison

| Feature | Threading | Multiprocessing |
|---|---|---|
| Execution unit | Thread | Process |
| Memory | Shared within process | Isolated by default |
| CPU parallelism in conventional GIL-enabled CPython | Limited by GIL | Can execute Python code in parallel |
| Communication | Shared objects, queues | IPC, queues, pipes, shared memory |
| Creation overhead | Lower | Higher |
| Synchronization | Locks, semaphores, etc. | Process-compatible locks, semaphores, etc. |
| Typical use | I/O-bound workloads | CPU-bound workloads |

**The main idea:** Use threading when tasks spend significant time waiting. Consider multiprocessing when tasks need substantial CPU computation and can benefit from using multiple CPU cores.

## Practical Exercise

Create a Python script that:

1. Defines a function that calculates the square of a number.
2. Creates four worker processes using `ProcessPoolExecutor`.
3. Submits the numbers 1 through 20.
4. Collects the results.
5. Prints the results in input order.

You should be able to explain:
- Why this can execute calculations in parallel.
- Why the main-module guard is needed.
- What the Futures represent.
- Why process creation and communication introduce overhead.

## Official Documentation

- [Python multiprocessing](https://docs.python.org/3/library/multiprocessing.html)
- [Python concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python pickle](https://docs.python.org/3/library/pickle.html)
