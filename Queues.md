<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A queue is a collection that provides _first-in-first-out_ (FIFO) semantics.
Queues are often used for communication between different processes and
therefore enforce synchronized access.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/QueueClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of queues.

```go
package main

import (
	fmt "fmt"
	syn "sync"
	fra "github.com/craterdog/go-collection-framework/v8"
)

func main() {
	// Create a wait group for synchronization.
	var wg = new(syn.WaitGroup)
	defer wg.Wait()

	// Create a new queue with a specific capacity.
	var queue = fra.QueueWithCapacity[int](12)
	fmt.Println("The empty queue:", queue)
	fmt.Println()

	// Add some values to the queue.
	for i := 1; i < 10; i++ {
		queue.AddValue(i)
		fmt.Println("Added value:", i)
	}
	fmt.Println()
	fmt.Println("The partially filled queue:", queue)
	fmt.Println()

	// Remove values from the queue in the background.
	wg.Add(1)
	go func() {
		defer wg.Done()
		var value int
		var ok = true
		for i := 1; ok; i++ {
			value, ok = queue.RemoveFirst()
			if ok {
				fmt.Println("Removed value:", value)
			}
		}
		fmt.Println("The closed queue:", queue)
		fmt.Println()
	}()

	// Add some more values to the queue.
	for i := 10; i < 31; i++ {
		queue.AddValue(i)
		fmt.Println("Added value:", i)
	}
	queue.CloseChannel()
}
```
The resulting output is:
```
The empty queue: &[ ](*queue_[int])

Added value: 1
Added value: 2
Added value: 3
Added value: 4
Added value: 5
Added value: 6
Added value: 7
Added value: 8
Added value: 9

The partially filled queue: &[
    1
    2
    3
    4
    5
    6
    7
    8
    9
](*queue_[int])

Added value: 10
Added value: 11
Added value: 12
Removed value: 1
Removed value: 2
Removed value: 3
Removed value: 4
Removed value: 5
Removed value: 6
Removed value: 7
Removed value: 8
Removed value: 9
Removed value: 10
Removed value: 11
Removed value: 12
Removed value: 13
Added value: 13
Added value: 14
Added value: 15
Added value: 16
Added value: 17
Added value: 18
Added value: 19
Added value: 20
Added value: 21
Added value: 22
Added value: 23
Added value: 24
Added value: 25
Added value: 26
Removed value: 14
Removed value: 15
Removed value: 16
Removed value: 17
Removed value: 18
Removed value: 19
Removed value: 20
Removed value: 21
Removed value: 22
Removed value: 23
Removed value: 24
Removed value: 25
Removed value: 26
Removed value: 27
Added value: 27
Added value: 28
Added value: 29
Added value: 30
Removed value: 28
Removed value: 29
Removed value: 30
The closed queue: &[ ](*queue_[int])

```

⚠️  Note that due to the multiple go routines running in the example, the output
will differ each time the example is run.

[Try it out in the Go Playground...](https://go.dev/play/p/3HQ4P-Y8t66)
