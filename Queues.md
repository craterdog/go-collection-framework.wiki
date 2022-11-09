<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A queue is a collection that provides _first-in-first-out_ symantics. Queues are
often used for communication between different processes and therefore enforce
synchronized access.

![UML Diagram](docs/images/Queues.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of queues.

```go
package main

import (
	fmt "fmt"
	syn "sync"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	// Create a wait group for synchronization.
	var wg = new(syn.WaitGroup)
	defer wg.Wait()

	// Create a new queue with a specific capacity.
	var queue = col.QueueWithCapacity[int](12)

	// Add values to the queue in bulk.
	for i := 1; i < 10; i++ {
		queue.AddValue(i)
		fmt.Printf("Added value %v\n", i)
	}

	// Remove values from the queue in the background.
	wg.Add(1)
	go func() {
		defer wg.Done()
		for i := 1; i < 101; i++ {
			var value, _ = queue.RemoveHead()
			fmt.Printf("Removed value %v\n", value)
		}
	}()

	// Add more values to the queue.
	for i := 10; i < 101; i++ {
		queue.AddValue(i)
		fmt.Printf("Added value %v\n", i)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/Y5fDao5ONH1)
