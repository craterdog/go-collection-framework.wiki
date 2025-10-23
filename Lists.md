<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A list is a collection that preserves the order of the values as they are added
and manipulated. Lists can be sorted by value using either the default (natural)
ranking function or a custom ranking function that is passed into the sort
request.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/ListClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of lists.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v8"
)

func main() {
	// Create a new list from an array.
	var list = fra.ListFromArray[string](
		[]string{"bar", "foo", "bax"},
	)
	fmt.Println("The initialized list:", list)
	fmt.Println()

	// Add some more values to the list.
	list.AppendValue("fuz")
	list.AppendValue("box")
	fmt.Println("The augmented list:", list)
	fmt.Println()

	// Change a value in the list.
	list.SetValue(2, "foz")
	fmt.Println("The updated list:", list)
	fmt.Println()

	// Insert a new value at the beginning of the list (slot 0).
	list.InsertValue(0, "bax")
	fmt.Println("The updated list:", list)
	fmt.Println()

	// Insert a new value at the end of the list (slot N).
	list.InsertValue(6, "bux")
	fmt.Println("The updated list:", list)
	fmt.Println()

	// Sort the values in the list.
	list.SortValues()
	fmt.Println("The sorted list:", list)
	fmt.Println()

	// Remove a value from the list.
	list.RemoveValue(4)
	fmt.Println("The shortened list:", list)
	fmt.Println()

	// Randomly shuffle the values in the list.
	list.ShuffleValues()
	fmt.Println("The shuffled list:", list)
	fmt.Println()

	// Remove all values from the list.
	list.RemoveAll()
	fmt.Println("The empty list:", list)
	fmt.Println()
}
```
The resulting output is:
```
The initialized list: &[
    "bar"
    "foo"
    "bax"
](*list_[string])

The augmented list: &[
    "bar"
    "foo"
    "bax"
    "fuz"
    "box"
](*list_[string])

The updated list: &[
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](*list_[string])

The updated list: &[
    "bax"
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](*list_[string])

The updated list: &[
    "bax"
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
    "bux"
](*list_[string])

The sorted list: &[
    "bar"
    "bax"
    "bax"
    "box"
    "bux"
    "foz"
    "fuz"
](*list_[string])

The shortened list: &[
    "bar"
    "bax"
    "bax"
    "bux"
    "foz"
    "fuz"
](*list_[string])

The shuffled list: &[
    "bux"
    "bax"
    "bar"
    "foz"
    "bax"
    "fuz"
](*list_[string])

The empty list: &[ ](*list_[string])
```

⚠️  Note that the resulting shuffled list will likely be different since the
shuffling algorithm is random.

[Try it out in the Go Playground...](https://go.dev/play/p/advG0--t-GG)
