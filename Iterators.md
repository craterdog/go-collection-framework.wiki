<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An `Iterator[Value]` is an agent that operates on a sequence of values. It has a
ratchet based system that locks into the slots between the values in the
sequence. At each slot the `Iterator[Value]` has access to the _previous_ value
and _next_ value in the sequence (assuming they exist). The slot at the start of
the collection has no previous value, and the slot at the end of the collection
has no next value.

![Slots](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Slots.jpg)

Each slot can be assigned a numeric label that specifies the number of values
that appear in the sequence prior to that particular slot. The label for the
slot before the first value in the sequence is always 0. The label after the last
value in the sequence is assigned the number of values in the sequence.

![Empty](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Empty.jpg)

For an empty sequence, both the starting and ending slots are assigned a label
of 0 since _neither_ slot has any values appearing before it in the sequence.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Iterators.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of `Iterator[Value]` agents.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the list class.
	var List = col.ListClass[string]()

	// Create a list and an iterator for it.
	var list = List.FromArray([]string{"foo", "bar", "baz"})
	var iterator = list.GetIterator()

	// Iterate over the values in order.
	fmt.Println("The list values in order:")
	for iterator.HasNext() {
		var value = iterator.GetNext()
		fmt.Println("\tvalue:", value)
	}
	fmt.Println()

	// Go to a specific value in the list.
	iterator.ToSlot(2)
	var value = iterator.GetPrevious()
	fmt.Println("The second value in the list is:", value)

	// Iterate over the values in reverse order.
	fmt.Println("The list values in reverse order:")
	iterator.ToEnd()
	for iterator.HasPrevious() {
		var value = iterator.GetPrevious()
		fmt.Println("\tvalue:", value)
	}
}
```
The resulting output is:
```
The list values in order:
	value: foo
	value: bar
	value: baz

The second value in the list is: bar
The list values in reverse order:
	value: baz
	value: bar
	value: foo
```
[Try it out in the Go Playground...](https://go.dev/play/p/OEY2rua_S_V)
