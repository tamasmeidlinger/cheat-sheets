# goroutine

- Goroutines provide concurrency.
- Multiple goroutines can execute in parallel if multiple CPU cores are available.
- Go's scheduler decides when and where goroutines execute.

A **goroutine** is a lightweight thread of execution managed by the Go runtime.

It allows a function to execute concurrently with other functions.

Unlike OS threads, goroutines are cheap to create and can number in the thousands or millions.

Example:

```go
package main

import (
    "fmt"
    "time"
)

func sayHello() {
    fmt.Println("Hello from goroutine!")
}

func main() {
    go sayHello()

    time.Sleep(time.Second)
}
```

The `go` keyword starts `sayHello()` as a goroutine.

## Goroutines vs. OS threads:

| Goroutine                       | OS thread                       |
|---------------------------------|---------------------------------|
| Managed by Go runtime           | Managed by OS                   |
| Lightweight                     | More resource-intensive         |
| Many can run on one thread      | More expensive to create        |
| Go scheduler manages execution  | OS scheduler manages execution  |

**Important:**

- Every Go program starts with at least one goroutine: the `main` goroutine.
- Goroutines share the same process memory.
- Multiple goroutines can execute concurrently.

**Remember**: A goroutine is essentially a lightweight independently executing function.

## Starting goroutines with go

When the `main` goroutine finishes, the entire program exits, even if other goroutines are still running.

Proper synchronization in later chapter.

```go
package main

import (
	"fmt"
	"time"
)

func FindLargest(nums []int) int {
	largest := nums[0]

	for i := 1; i < len(nums); i++ {
		if nums[i] > largest {
			largest = nums[i]
		}
	}

	return largest
}

func main() {
	slice1 := []int{2, 7, 11, 4, 8, 25}
	slice2 := []int{3, 10, 12, 9, 64, 89, 101, 454, 25}
	slice3 := append(slice1, slice2...)
	slice4 := append(slice3, slice3...)

	go fmt.Println("slice1", FindLargest(slice1))
	go fmt.Println("slice2", FindLargest(slice2))
	go fmt.Println("slice3", FindLargest(slice3))
	go fmt.Println("slice4", FindLargest(slice4))

	time.Sleep(time.Second)
}
```

## Goroutine lifecycle

A goroutine has a simple lifecycle:

1. **Created** – A function is called using go.
2. **Runnable** – It's ready to execute but waiting for CPU time.
3. **Running** – The Go scheduler gives it execution time.
4. **Blocked** – It's waiting for something (e.g. channel data, a mutex, or I/O).
5. **Completed** – Its function returns, and the goroutine terminates.

```go
func main() {
    go func() {
        fmt.Println("Working...")
        time.Sleep(time.Second)
        fmt.Println("Finished!")
    }()

    time.Sleep(2 * time.Second)
}
```

The goroutine:

- Starts executing.
- Prints Working....
- Blocks while sleeping.
- Becomes runnable again after one second.
- Prints Finished!.
- Terminates.

**Important**: Once a goroutine completes, it cannot be restarted. You must create a new one.

# Channels

A **channel** is a communication mechanism that allows goroutines to send and receive data between each other.

**Create a channel:**

```go
ch := make(chan int)
```

This creates a channel that can transport `int` values.

Goroutines execute independently. Sometimes they need to exchange information or coordinate their work.

Channels provide a way to do that safely.

```go
ch := make(chan string)

go func() {
    ch <- "Hello from goroutine"
}()

msg := <-ch

fmt.Println(msg)
```

| Syntax | Meaning |
|------|-------|
| `ch <- value` | Send value into channel |
| `value := <-ch` | Receive value from channel |

**Important:**

- Channels have a specific type (`int`, `string`, etc.).
- Multiple goroutines can use the same channel.
- By default, channels are unbuffered.
- Sending and receiving on an unbuffered channel synchronizes the goroutines.

**Channels are blocking by default.**

With an **unbuffered** channel:

- Sending blocks until another goroutine receives.
- Receiving blocks until another goroutine sends.

Example of blocking:

```go
func main() {
    ch := make(chan int)

    ch <- 42 // Blocks forever!
}
```

The main goroutine tries to send 42, but nobody is receiving it.

Go will eventually detect a deadlock and terminate the program.

## Buffered vs. unbuffered channels

**Unbuffered channel**

```go
ch := make(chan int)
```

- Capacity is `0`.
- Sending blocks until another goroutine receives.
- Receiving blocks until another goroutine sends.

**Buffered channel**

```go
ch := make(chan int, 3)
```

- Capacity is `3`.
- Can hold up to 3 values without a receiver.
- Sending blocks only when the buffer is full.
- Receiving blocks only when the buffer is empty.

Example:

```go
func main() {
    ch := make(chan int, 2)

    ch <- 10
    ch <- 20

    fmt.Println(<-ch) // 10
    fmt.Println(<-ch) // 20
}
```

No goroutines are needed here because the buffer has enough capacity.

## Closing channels

```go
close(ch)
```

```go
func main() {
    ch := make(chan int, 3)

    ch <- 10
    ch <- 20

    close(ch)

    fmt.Println(<-ch) // 10
    fmt.Println(<-ch) // 20
}
```

Even after closing, you can still receive values that are already buffered.

Once all buffered values have been received, further receives return the zero value of the channel's type.

You can check whether a channel is closed using the two-value receive:

```go
value, ok := <-ch

if !ok {
    fmt.Println("Channel is closed")
}
```

- `ok == true`: A value was received.
- `ok == false`: Channel is closed and empty.

**Important rules:**

1. You cannot send to a closed channel (causes panic).
2. You cannot close an already closed channel (causes panic).
3. Receiving from a closed channel is allowed.
4. Only the sender should normally close a channel, not the receiver.

## `select` statements

A `select` lets a goroutine wait on multiple channel operations simultaneously.

It executes whichever channel operation is ready first.

Think of it as a `switch` statement, but for channels.

```go
package main

import (
	"fmt"
)

func main() {
	ch1 := make(chan int)
	ch2 := make(chan int)

	go func() {
		ch1 <- 42 + 123 + 43 // 208
	}()

	go func() {
		ch2 <- 43*12 + 143 // 659
	}()

	// If you comment this out default always wins
	// time.Sleep(time.Second)

	select {
	case msg := <-ch1:
		fmt.Println(msg)

	case msg := <-ch2:
		fmt.Println(msg)

	default:
		fmt.Println("Nothing available")
	}
}
```

Here:

- select waits for either channel.
- If `ch1` is ready, it receives from `ch1`.
- If `ch2` is ready, it receives from `ch2`.
- If both are ready, Go chooses one pseudo-randomly.

You can add `default` to avoid blocking.

If no channel operation is ready, default executes immediately.

## WaitGroups

A WaitGroup lets you wait for multiple goroutines to finish before continuing.

It's part of Go's `sync` package.

Three important methods:

| Method | Purpose |
|-------|--------|
| `Add(n)` | Increases the counter by `n` |
| `Done()` | Decreases the counter by `1` |
| `Wait()` | Blocks until the counter reaches `0` |

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup

	wg.Add(2) // Expect 2 goroutines

	go func() {
		defer wg.Done()
		fmt.Println("Task 1")
	}()

	go func() {
		defer wg.Done()
		fmt.Println("Task 2")
	}()

	wg.Wait()

	fmt.Println("All tasks finished")
}
```

```go
package main

import (
	"fmt"
)

func ReturnInt(ch chan ReturnValues, order int, iter int) {
	result := 0
	for i := 0; i < iter; i++ {
		result += i
	}
	ch <- ReturnValues{Number: result, Order: order}

}

type ReturnValues struct {
	Number int
	Order  int
}

func main() {
	ch := make(chan ReturnValues, 2)

	go ReturnInt(ch, 1, 100)
	go ReturnInt(ch, 2, 10000)

	num1 := <-ch
	num2 := <-ch

	fmt.Println(num1)
	fmt.Println(num2)
}
```

# Mutexes and shared memory

A **mutex (mutual exclusion lock)** prevents multiple goroutines from accessing shared data simultaneously when at least one is modifying it.

It is part of Go's `sync` package.

Imagine two goroutines incrementing the same variable:

```go
var counter int

go func() {
    counter++
}()

go func() {
    counter++
}()
```

This can cause a race condition because their operations can overlap unpredictably.

## Using a mutex

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var counter int
	var mu sync.Mutex
	var wg sync.WaitGroup

	wg.Add(10)

	for i := 0; i < 10; i++ {
		go func() {
			defer wg.Done()

			mu.Lock()
			counter++
			defer mu.Unlock()
		}()
	}

	wg.Wait()

	fmt.Println(counter)
}
```

**How it works**

| Method | Purpose |
|----|-----|
| `mu.Lock()` | Acquires the lock. Other goroutines must wait. |
| `mu.Unlock()` | Releases the lock. Another goroutine can acquire it. |

**Important**: Always make sure to unlock a mutex. A common pattern is:

```go
mu.Lock()
defer mu.Unlock()
```

**Shared memory vs. channels**

| Shared memory + mutex	| Channels |
|---------|---------|
| Goroutines access the same data | Goroutines exchange data |
| Mutex protects shared data | Channel coordinates communication |
| Useful for shared counters, maps, state | Useful for task queues, pipelines |

# Go's Race Detector

Go has a built-in **race detector** that helps identify data races in your program.

Instead of manually trying to find every unsafe access to shared memory, you can ask Go to detect them while your program runs.

## How to use it

Run your program with:

```bash
go run -race main.go
```


Or build it with:

```bash
go build -race
```

# Common concurrency patterns

## Worker Pool

A fixed number of goroutines process tasks from a shared channel.

Example use case: Processing 1,000 files using only 5 workers instead of creating 1,000 goroutines.

```
Task producer
    |
Jobs Channel
    |
Worker1 Worker2 Worker3 ...
```

## Fan-out / Fan-in

**Fan-out**: Distribute work across multiple goroutines.

**Fan-in**: Combine their results into one channel.

**Example**: Three goroutines independently fetch information from different APIs, then their results are collected into one channel.

## Pipeline

A pipeline consists of multiple stages. Each stage processes data and sends it to the next stage through a channel.

**Example**: Processing uploaded images.

```
Stage 1: Read images
    |
Stage 2: Resize images
    |
Stage 3: Save images
```

Each stage can run concurrently and communicate through channels.

## Cancellation with Context

Sometimes you need to stop goroutines before they finish.

Go provides the `context` package for cancellation and deadlines.

**Example**: An HTTP request is cancelled, so the background work associated with it should stop too.

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
    select {
    case <-ctx.Done():
        fmt.Println("Goroutine cancelled")
        return
    }
}()

cancel()
```

`cancel()` signals cancellation through `ctx.Done()`.

## Examples

### Worker Pool

```go
package main

import (
	"fmt"
	"sync"
)

func worker(id int, jobs <-chan int, wg *sync.WaitGroup) {
	// jobs <-chan int means receive-only channel

	defer wg.Done()

	for job := range jobs {
		fmt.Printf("Worker %d processing job %d\n", id, job)
	}
}

func main() {
	// Jobs
	jobs := make(chan int, 10)

	var wg sync.WaitGroup

	// Start 3 workers
	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go worker(i, jobs, &wg)
	}

	// Add 10 jobs
	for i := 1; i <= 10; i++ {
		jobs <- i
	}

	close(jobs)

	wg.Wait()

	fmt.Println("All jobs completed")
}
```

| Channel state | What happens? |
|-------|--------|
| Channel is empty and open | Waits for another value |
| Channel has values | Receives and processes them |
| Channel is empty and closed | Exits the loop |
| Channel is closed but has buffered values | Processes remaining values first |
