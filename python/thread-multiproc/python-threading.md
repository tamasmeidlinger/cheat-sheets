# Threading

Working with OS threads in Python using the `threading` module and `concurrent.futures`.

`threading.Thread` creates and manages OS threads.

## Creating and Starting Threads

Python provides the built-in `threading` module for creating and managing threads.

### Creating a Thread

```python
import threading
import time

def worker():
    print("Worker started")
    time.sleep(2)
    print("Worker finished")

thread = threading.Thread(target=worker)

thread.start()

print("Main thread continues")

thread.join()

print("All done")
```

### Important Methods

| Method | Purpose |
|---|---|
| `Thread()` | Creates a thread object. |
| `start()` | Starts a new OS thread, which executes the target function. |
| `run()` | Executes the target function directly in the current thread. |
| `join()` | Makes the calling thread wait until this thread finishes. |

### `start()` vs. `run()`

- `start()` starts a new OS thread.
- `run()` executes the target function in the current thread. It does not create a new thread.

**Important:** Creating a `Thread` object does not start a thread. Calling `start()` does.

## Passing Arguments to Threads

Arguments for the target function can be passed using `args` and `kwargs`.

### Example

```python
import threading

def worker(name, greeting):
    print(f"{greeting}, {name}!")

thread = threading.Thread(
    target=worker,
    args=("Alice",),
    kwargs={"greeting": "Hello"}
)

thread.start()
thread.join()
```

Output:

```text
Hello, Alice!
```

### Understanding `args` and `kwargs`

| Argument | Purpose | Type |
|---|---|---|
| `target` | Function the thread executes. | Callable |
| `args` | Positional arguments passed to the function. | Tuple |
| `kwargs` | Keyword arguments passed to the function. | Dictionary |

**Important:**
- `args=("Alice",)` passes `"Alice"` as the first positional argument.
- `kwargs={"greeting": "Hello"}` passes `"Hello"` as the `greeting` keyword argument.
- The comma in `("Alice",)` is necessary because it creates a one-element tuple.

**Remember:** `args` and `kwargs` are arguments for your target function, not for the thread itself.

## Thread Lifecycle

A thread goes through different states during its lifetime.

### Thread States

| State | Meaning |
|---|---|
| Created | Thread object exists but hasn't started. |
| Runnable | Ready to execute but waiting for CPU time. |
| Running | Currently executing on a CPU. |
| Waiting / Blocked | Waiting for something, such as a timer, I/O or lock. |
| Finished | Target function has returned or raised an exception. |

These are conceptual OS thread states. Python's `Thread` API does not expose all of them directly.

### Checking Thread Status

Python provides `is_alive()`:

```python
import threading
import time

def worker():
    time.sleep(2)

thread = threading.Thread(target=worker)

print(thread.is_alive())  # False

thread.start()

print(thread.is_alive())  # True

thread.join()

print(thread.is_alive())  # False
```

### Important Rules

- A `Thread` object can only be started once.
- `start()` creates the new execution thread.
- `join()` waits for the thread to finish.
- `is_alive()` checks whether the thread has started and hasn't finished.

**Remember:** The Python `Thread` object represents a thread managed by the OS.

## Daemon vs. Non-Daemon Threads

Python threads can be either daemon or non-daemon.

The difference is how they affect program termination.

### Non-Daemon Threads

A **non-daemon thread** keeps the Python process alive until it finishes.

This is the default behavior.

### Daemon Threads

A **daemon thread** does not prevent the Python process from exiting.

When no non-daemon threads remain, Python can exit even if daemon threads are still running.

### Example

```python
import threading
import time

def worker():
    while True:
        print("Working...")
        time.sleep(1)

thread = threading.Thread(
    target=worker,
    daemon=True
)

thread.start()

time.sleep(3)
print("Main thread finished")
```

The daemon thread won't keep the program alive after the main thread finishes.

### Comparison

| Non-Daemon | Daemon |
|---|---|
| Default thread type. | Must be explicitly enabled. |
| Keeps process alive until finished. | Does not keep process alive. |
| Suitable for important work. | Suitable for background tasks that can be abandoned. |

**Important:** Daemon threads can be stopped abruptly when Python exits. They might not finish cleanup operations, so don't use them for work that must complete reliably.

The term comes from Unix **daemons**: background processes that run services without direct user interaction.

## Thread Names and Identifiers

Python lets you give threads names and inspect their identifiers.

### Example

```python
import threading

def worker():
    current = threading.current_thread()

    print("Name:", current.name)
    print("Thread ID:", current.ident)
    print("OS Thread ID:", current.native_id)

thread = threading.Thread(
    target=worker,
    name="DownloadWorker"
)

thread.start()
thread.join()
```

### Important Attributes

| Attribute | Meaning |
|---|---|
| `name` | Human-readable thread name. |
| `ident` | Python's thread identifier. |
| `native_id` | Thread ID assigned by the operating system. |

You can also get the currently executing thread using:

```python
threading.current_thread()
```

**Remember:** Thread names help with debugging, while identifiers help distinguish threads programmatically.

## Locks (`threading.Lock`)

A **Lock** protects shared data by allowing only one thread at a time to enter a protected section.

### Example: Preventing a Race Condition

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter

    for _ in range(100_000):
        with lock:
            counter += 1

threads = [
    threading.Thread(target=increment)
    for _ in range(2)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()

print(counter)  # 200000
```

### How It Works

1. `threading.Lock()` creates a lock.
2. `with lock:` attempts to acquire it.
3. If another thread holds it, this thread waits.
4. Once acquired, the thread executes the protected code.
5. When execution leaves the `with` block, the lock is automatically released.

### Two Ways to Use a Lock

**Using a context manager (recommended):**

```python
with lock:
    counter += 1
```

**Manually acquiring and releasing:**

```python
lock.acquire()

try:
    counter += 1
finally:
    lock.release()
```

The `finally` block ensures the lock is released even if an exception occurs.

### Important Methods

| Method | Purpose |
|---|---|
| `acquire()` | Acquires the lock, waiting if necessary. |
| `release()` | Releases the lock. |
| `locked()` | Checks whether the lock is currently acquired. |

**Remember:** A lock provides mutual exclusion. It prevents multiple threads from entering the same protected section simultaneously, provided they all use that lock.

## RLock — Reentrant Locks

An **RLock (Reentrant Lock)** allows the same thread to acquire a lock multiple times without blocking itself.

### Why Do We Need It?

A normal `Lock` cannot be acquired again by the same thread while that thread already holds it. Trying to do so causes the thread to wait for itself.

An `RLock` allows this.

### Example

```python
import threading

lock = threading.RLock()

def function_a():
    with lock:
        print("Function A")
        function_b()

def function_b():
    with lock:
        print("Function B")

thread = threading.Thread(target=function_a)
thread.start()
thread.join()
```

### What Happens?

1. Thread enters `function_a()` and acquires the lock.
2. `function_a()` calls `function_b()`.
3. `function_b()` tries to acquire the same lock.
4. Because it's the same thread, the `RLock` allows it.
5. `function_b()` finishes and releases one acquisition.
6. `function_a()` finishes and releases the other acquisition.

### Lock vs. RLock

| Lock | RLock |
|---|---|
| Cannot be acquired again by its owning thread. | Can be acquired multiple times by its owning thread. |
| Provides mutual exclusion. | Provides reentrant mutual exclusion. |
| One release is required for one acquisition. | Must be released as many times as it was acquired. |

**Remember:** Use `RLock` when the same thread may need to acquire a lock again, for example through nested function calls.

## Semaphores (`threading.Semaphore`)

A **Semaphore** limits how many threads can access a resource simultaneously.

Unlike a `Lock`, which allows only one thread at a time, a semaphore can allow multiple threads.

### Example: Limiting Concurrent Access

Imagine a service that allows a maximum of three simultaneous connections.

```python
import threading
import time

semaphore = threading.Semaphore(3)

def worker():
    with semaphore:
        print("Using resource")
        time.sleep(2)
        print("Finished")

threads = [
    threading.Thread(target=worker)
    for _ in range(6)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

### How It Works

1. `Semaphore(3)` creates three available permits.
2. Each thread must acquire a permit before entering.
3. Only three threads can hold permits simultaneously.
4. Additional threads wait until a permit is released.
5. Leaving the `with` block automatically releases the permit.

A semaphore maintains a counter of available permits.

### Important Methods

| Method | Purpose |
|---|---|
| `acquire()` | Acquires a permit, waiting if none are available. |
| `release()` | Releases a permit. |

### Lock vs. Semaphore

| Lock | Semaphore |
|---|---|
| Allows one thread at a time. | Allows a limited number of threads. |
| Provides mutual exclusion. | Controls concurrent access capacity. |
| Typically protects critical sections. | Often limits access to a pool of resources. |

**Remember:** A lock controls exclusive access; a semaphore controls how many threads can access something simultaneously.

## Events (`threading.Event`)

An **Event** is a synchronization mechanism that allows threads to signal each other using a shared boolean flag.

Think of it as a notification signal: one thread signals that something has happened, and other threads can wait for that signal.

### Example: Waiting for a Signal

```python
import threading
import time

event = threading.Event()

def worker():
    print("Worker: Waiting for signal...")
    event.wait()
    print("Worker: Signal received!")

thread = threading.Thread(target=worker)
thread.start()

time.sleep(2)

print("Main: Sending signal")
event.set()

thread.join()
```

### How It Works

1. `Event()` creates an event with its flag initially set to `False`.
2. The worker calls `event.wait()` and blocks.
3. The main thread calls `event.set()`.
4. The flag becomes `True`, waking all threads waiting on that event.
5. The worker continues.

### Important Methods

| Method | Purpose |
|---|---|
| `set()` | Sets the flag to `True` and wakes waiting threads. |
| `clear()` | Resets the flag to `False`. |
| `wait()` | Waits until the flag becomes `True`. |
| `is_set()` | Checks whether the flag is `True`. |

**Important:** Once set, the event stays set until `clear()` is called. New threads calling `wait()` while it is set continue immediately.

### Event vs. Lock

| Event | Lock |
|---|---|
| Signals that something has happened. | Controls exclusive access to shared data. |
| Can wake multiple waiting threads. | Allows one thread to hold it at a time. |
| Uses a boolean flag. | Uses acquired/released states. |

**Remember:** A Lock controls access; an Event communicates that something is ready or has happened.

## Conditions (`threading.Condition`)

A **Condition** allows threads to wait until a particular condition becomes true, while coordinating access to shared data using an underlying lock.

It's useful when one thread depends on another thread changing some shared state.

### Example: Waiting for Data

```python
import threading
import time

condition = threading.Condition()
data_ready = False

def consumer():
    global data_ready

    with condition:
        while not data_ready:
            condition.wait()

        print("Data is ready!")

def producer():
    global data_ready

    time.sleep(2)

    with condition:
        data_ready = True
        condition.notify()

consumer_thread = threading.Thread(target=consumer)
producer_thread = threading.Thread(target=producer)

consumer_thread.start()
producer_thread.start()

consumer_thread.join()
producer_thread.join()
```

### How It Works

1. Consumer acquires the condition's lock.
2. It checks whether `data_ready` is `True`.
3. Since it isn't, `condition.wait()` releases the lock and makes the consumer wait.
4. Producer acquires the lock and changes `data_ready` to `True`.
5. Producer calls `condition.notify()` to wake a waiting thread.
6. Consumer wakes up and reacquires the lock.
7. Consumer checks the condition again and continues.

### Important Methods

| Method | Purpose |
|---|---|
| `wait()` | Releases the lock and waits for notification. Reacquires the lock when awakened. |
| `notify()` | Wakes one waiting thread. |
| `notify_all()` | Wakes all waiting threads. |

### Why Use `while` Instead of `if`?

A notification does not guarantee that the condition is still true when the thread wakes up.

A thread should always check the condition again while holding the lock.

It may also wake up without a notification, which is called a **spurious wakeup**.

### Event vs. Condition

| Event | Condition |
|---|---|
| Uses a boolean flag. | Usually checks a shared state or condition. |
| Signals that something happened. | Coordinates waiting around a condition. |
| Does not require manually managing an associated lock. | Uses an underlying lock to protect shared state. |

**Remember:** A Condition combines a lock with a way for threads to wait for and signal changes in shared state.

## Barriers (`threading.Barrier`)

A **Barrier** makes multiple threads wait until all of them have reached a particular point before any of them continue.

Think of it as a meeting point: nobody proceeds until everyone has arrived.

### Example

Imagine three threads performing separate preparation tasks. They should all start the next phase together.

```python
import threading
import time

barrier = threading.Barrier(3)

def worker(name):
    print(f"{name}: Preparing...")
    time.sleep(2)

    print(f"{name}: Waiting at barrier")
    barrier.wait()

    print(f"{name}: Starting next phase!")

threads = [
    threading.Thread(target=worker, args=(f"Thread {i}",))
    for i in range(3)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

### How It Works

1. `Barrier(3)` creates a barrier requiring three threads.
2. Each thread performs its preparation.
3. Each thread calls `barrier.wait()`.
4. The first two threads wait.
5. When the third thread arrives, all three are released.
6. They continue execution.

### Important Methods

| Method | Purpose |
|---|---|
| `wait()` | Waits until all participating threads reach the barrier. |
| `reset()` | Resets the barrier to its initial state. |
| `abort()` | Puts the barrier into a broken state, releasing waiting threads with an error. |

### Condition vs. Barrier

| Condition | Barrier |
|---|---|
| Waits for a specific condition to become true. | Waits for a specified number of threads to arrive. |
| Usually coordinated through shared state. | Coordinates threads at a synchronization point. |
| Uses `wait()` and `notify()`. | Uses `wait()`. |

**Remember:** A Condition waits for a condition; a Barrier waits for participants.

## Thread-Safe Queues (`queue.Queue`)

A **thread-safe queue** allows multiple threads to exchange data safely without manually implementing locks.

Python provides `queue.Queue` for this purpose.

### Example: Communication Between Threads

```python
import threading
import queue
import time

tasks = queue.Queue()

def producer():
    for i in range(3):
        tasks.put(f"Task {i}")
        print(f"Produced Task {i}")

def consumer():
    while True:
        task = tasks.get()

        try:
            if task is None:
                break

            print(f"Processing {task}")
            time.sleep(1)

        finally:
            tasks.task_done()

consumer_thread = threading.Thread(target=consumer)
producer_thread = threading.Thread(target=producer)

consumer_thread.start()
producer_thread.start()

producer_thread.join()

tasks.put(None)  # Tell consumer to stop

tasks.join()
consumer_thread.join()
```

### Important Queue Methods

| Method | Purpose |
|---|---|
| `put(item)` | Adds an item. Blocks if a bounded queue is full. |
| `get()` | Retrieves an item. Blocks if the queue is empty. |
| `task_done()` | Signals that a retrieved item has been processed. |
| `join()` | Waits until all queued items have been marked as done. |
| `empty()` | Checks whether the queue appears empty. |
| `qsize()` | Returns the approximate number of queued items. |

### Bounded vs. Unbounded Queues

```python
queue.Queue()          # Unbounded queue
queue.Queue(maxsize=5) # Maximum 5 items
```

A bounded queue provides **backpressure**: when the queue is full, producers must wait until consumers remove items.

### Why Use a Queue Instead of a Shared List?

`queue.Queue` handles synchronization internally:
- Multiple threads can safely add and retrieve items.
- Consumers can wait when the queue is empty.
- Producers can wait when a bounded queue is full.

**Remember:** A queue is a safe communication channel between threads. It is especially useful for producer-consumer architectures.

## Thread Pools (`ThreadPoolExecutor`)

A **thread pool** is a collection of reusable worker threads managed by Python.

Instead of manually creating a new thread for every task, you submit tasks to the pool, and available worker threads execute them.

Python provides `ThreadPoolExecutor` through `concurrent.futures`.

### Example

```python
import time
from concurrent.futures import ThreadPoolExecutor

def download_file(name):
    print(f"Downloading {name}")
    time.sleep(2)
    return f"{name} downloaded"

with ThreadPoolExecutor(max_workers=3) as executor:

    futures = [
        executor.submit(download_file, f"File {i}")
        for i in range(5)
    ]

    for future in futures:
        print(future.result())
```

### How It Works

1. `ThreadPoolExecutor(max_workers=3)` creates a pool with up to three worker threads.
2. `executor.submit()` submits a function and its arguments to the pool.
3. Available workers pick up submitted tasks.
4. Each `submit()` returns a **Future** object.
5. `future.result()` retrieves the result, waiting if necessary.
6. Exiting the `with` block shuts down the executor and waits for submitted tasks to finish.

### What Is a Future?

A **Future** represents the result of an operation that hasn't necessarily finished yet.

It allows you to check whether the task has completed and retrieve its result later.

### Important Methods

| Method | Purpose |
|---|---|
| `submit()` | Submits one task and returns a Future. |
| `map()` | Submits a function over multiple inputs and returns results in input order. |
| `result()` | Retrieves a Future's result; waits if necessary. |
| `done()` | Checks whether the task has finished. |
| `cancel()` | Attempts to cancel a task that hasn't started. |
| `shutdown()` | Shuts down the executor. |

### Thread vs. Thread Pool

| Manual Threads | Thread Pool |
|---|---|
| Create threads individually. | Manages a collection of workers. |
| You manage thread creation and joining. | Executor manages worker lifecycle. |
| More manual coordination. | Convenient for submitting many tasks. |

**Remember:** A thread pool reuses a limited number of worker threads to execute many tasks.

---
