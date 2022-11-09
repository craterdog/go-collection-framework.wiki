<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A stack is a collection that provides _last-in-first-out_ symantics. They are
often used during recursive processing and therefore allow a maximum capacity
to be set.

![UML Diagram](docs/images/Stacks.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of stacks.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var stack = col.Stack[string]()
	stack.AddValue("foo")
	stack.AddValue("bar")
	stack.AddValue("baz")
	fmt.Printf("The initial stack: %v\n", stack.AsArray())

	var top = stack.RemoveTop()
	fmt.Printf("The top value was removed: %v\n", top)

	fmt.Printf("The new stack: %v\n", stack.AsArray())

	top = stack.GetTop()
	fmt.Printf("The new top value: %v\n", top)

	stack.RemoveAll()
	var isEmpty = stack.IsEmpty()
	fmt.Printf("The stack is now empty: %v\n", isEmpty)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/U3G_LHX_QQg)
