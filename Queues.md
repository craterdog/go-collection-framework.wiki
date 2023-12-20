<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A queue is a collection that provides _first-in-first-out_ (FIFO) semantics.
Queues are often used for communication between different processes and
therefore enforce synchronized access.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Queues.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of queues.

```go
package main

import (
	fmt "fmt"
	syn "sync"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the Queue class.
	var Queue = col.Queue[int]()

	// Create a wait group for synchronization.
	var wg = new(syn.WaitGroup)
	defer wg.Wait()

	// Create a new queue with a specific capacity.
	var queue = Queue.WithCapacity(12)
	fmt.Println("The empty queue:", queue)

	// Add some values to the queue.
	for i := 1; i < 10; i++ {
		queue.AddValue(i)
		fmt.Println("Added value:", i)
	}
	fmt.Println("The partially filled queue:", queue)

	// Remove values from the queue in the background.
	wg.Add(1)
	go func() {
		defer wg.Done()
		var value int
		var ok = true
		for i := 1; ok; i++ {
			value, ok = queue.RemoveHead()
			if ok {
				fmt.Println("Removed value:", value)
			}
		}
		fmt.Println("The closed queue:", queue)
	}()

	// Add some more values to the queue.
	for i := 10; i < 31; i++ {
		queue.AddValue(i)
		fmt.Println("Added value:", i)
	}
	queue.CloseQueue()
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/lnTFWDhrOb0)
