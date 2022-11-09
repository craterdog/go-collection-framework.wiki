<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An iterator is an agent that operates on a sequence of values. It has a ratchet
based system that locks into the slots between the values in the sequence. At
each slot the iterator has access to the _previous_ value and _next_ value in the
sequence (assuming they exist). The slot at the start of the collection has no
previous value, and the slot at the end of the collection has no next value.

![Iterator](docs/images/Iterator.jpg)

Each slot can be assigned a numeric label that specifies the number of values
that appear in the sequence prior to that particular slot. The label for the
slot before the first value in the sequence is always 0. The label after the last
value in the sequence is assigned the number of values in the sequence.

![Empty](docs/images/Empty.jpg)

For an empty sequence, both the starting and ending slots are assigned a label
of 0 since _neither_ slot has any values appearing before it in the sequence.

![UML Diagram](docs/images/Iterators.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of iterators.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	list := col.ListFromArray[string]([]string{"foo", "bar", "baz"})
	iterator := col.Iterator[string](list)

	fmt.Printf("The list values in order:\n")
	for iterator.HasNext() {
		value := iterator.GetNext()
		fmt.Printf("\tvalue: %v\n", value)
	}

	iterator.ToSlot(2)
	value := iterator.GetPrevious()
	fmt.Printf("The second value is: %v\n", value)

	fmt.Printf("The list values in reverse order:\n")
	iterator.ToEnd()
	for iterator.HasPrevious() {
		value := iterator.GetPrevious()
		fmt.Printf("\tvalue: %v\n", value)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/0vsa7pqJ1a8)
