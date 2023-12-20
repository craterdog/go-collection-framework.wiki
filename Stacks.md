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
	// Retrieve the namespace for the Stack class.
	var Stack = col.Stack[string]()

	// Create a new empty Stack.
	var stack = Stack.Empty()
	fmt.Println("The empty Stack:", stack)

	// Add some values to it.
	stack.AddValue("foo")
	fmt.Println("The Stack with one value on it:", stack)
	stack.AddValue("bar")
	fmt.Println("The Stack with two values on it:", stack)
	stack.AddValue("baz")
	fmt.Println("The Stack with three values on it:", stack)

	// Remove the top value from the Stack.
	var top = stack.RemoveTop()
	fmt.Println("The top value was:", top)
	fmt.Println("The Stack with only two values on it:", stack)

	// Peek at the top value on the Stack.
	top = stack.GetTop()
	fmt.Println("The current top value is:", top)

	// Remove all values from the Stack.
	stack.RemoveAll()
	fmt.Println("The Stack with no more values on it:", stack)
	var isEmpty = stack.IsEmpty()
	fmt.Println("The Stack is now empty?", isEmpty)
}
```
The resulting output is:
```
The empty Stack: [ ](Stack)

The Stack with one value on it: ["foo"](Stack)

The Stack with two values on it: [
    "bar"
    "foo"
](Stack)

The Stack with three values on it: [
    "baz"
    "bar"
    "foo"
](Stack)

The top value was: baz
The Stack with only two values on it: [
    "bar"
    "foo"
](Stack)

The current top value is: bar
The Stack with no more values on it: [ ](Stack)

The Stack is now empty? true
```
[Try it out in the Go Playground...](https://go.dev/play/p/PJTzlvckQV6)
