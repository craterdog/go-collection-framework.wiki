<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
A stack is a collection that provides _last-in-first-out_ (LIFO) semantics. They
are often used during recursive processing and therefore allow a maximum capacity
to be set.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Stack%20Class%20Model.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of stacks.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v5"
)

func main() {
	// Create a new empty stack.
	var stack = fra.Stack[string]()
	fmt.Println("The empty stack:", stack)
	fmt.Println()

	// Add some values to it.
	stack.AddValue("foo")
	fmt.Println("The stack with one value on it:", stack)
	fmt.Println()
	stack.AddValue("bar")
	fmt.Println("The stack with two values on it:", stack)
	fmt.Println()
	stack.AddValue("baz")
	fmt.Println("The stack with three values on it:", stack)
	fmt.Println()

	// Remove the top value from the stack.
	var top = stack.RemoveLast()
	fmt.Println("The top value was:", top)
	fmt.Println()
	fmt.Println("The stack with only two values on it:", stack)
	fmt.Println()

	// Remove all values from the stack.
	stack.RemoveAll()
	fmt.Println("The stack with no more values on it:", stack)
	fmt.Println()
	var isEmpty = stack.IsEmpty()
	fmt.Println("The stack is now empty?", isEmpty)
	fmt.Println()
}
```
The resulting output is:
```
The empty stack: &[ ](*stack_[string])

The stack with one value on it: &[
    "foo"
](*stack_[string])

The stack with two values on it: &[
    "bar"
    "foo"
](*stack_[string])

The stack with three values on it: &[
    "baz"
    "bar"
    "foo"
](*stack_[string])

The top value was: baz

The stack with only two values on it: &[
    "bar"
    "foo"
](*stack_[string])

The stack with no more values on it: &[ ](*stack_[string])

The stack is now empty? true

```
[Try it out in the Go Playground...](https://go.dev/play/p/JDKTpD7yN0u)
