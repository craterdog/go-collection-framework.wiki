<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A stack is a collection that provides _last-in-first-out_ (LIFO) semantics. They
are often used during recursive processing and therefore allow a maximum capacity
to be set.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Stacks.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of stacks.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the stack class.
	var Stack = col.StackClass[string]()

	// Create a new empty stack.
	var stack = Stack.Empty()
	fmt.Println("The empty stack:", stack)

	// Add some values to it.
	stack.AddValue("foo")
	fmt.Println("The stack with one value on it:", stack)
	stack.AddValue("bar")
	fmt.Println("The stack with two values on it:", stack)
	stack.AddValue("baz")
	fmt.Println("The stack with three values on it:", stack)

	// Remove the top value from the stack.
	var top = stack.RemoveTop()
	fmt.Println("The top value was:", top)
	fmt.Println("The stack with only two values on it:", stack)

	// Peek at the top value on the stack.
	top = stack.GetTop()
	fmt.Println("The current top value is:", top)

	// Remove all values from the stack.
	stack.RemoveAll()
	fmt.Println("The stack with no more values on it:", stack)
	var isEmpty = stack.IsEmpty()
	fmt.Println("The stack is now empty?", isEmpty)
}
```
The resulting output is:
```
The empty stack: [ ](Stack)
The stack with one value on it: ["foo"](Stack)
The stack with two values on it: [
    "bar"
    "foo"
](Stack)
The stack with three values on it: [
    "baz"
    "bar"
    "foo"
](Stack)
The top value was: baz
The stack with only two values on it: [
    "bar"
    "foo"
](Stack)
The current top value is: bar
The stack with no more values on it: [ ](Stack)
The stack is now empty? true
```
[Try it out in the Go Playground...](https://go.dev/play/p/4rKI0oD2uim)
