<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
This module provides a universal constructor for each agent and collection type.
Each constructor takes a variable number of arguments that are used to determine
which actual constructor should be called.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Constructors.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of the universal constructors.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v4"
)

func main() {
	// Create a new array collection of size 3 from a primitive array.
	var array = col.Array[int64](3, []int64{1, 2, 3})
	fmt.Println(array)

	// Create a new map collection from a CDCN source string.
	var notation = col.CDCN()
	var map_ = col.Map[string, int64](notation, `["alpha": 1, "beta": 2, "gamma": 3](Map)`)
	fmt.Println(map_)

	// Create a new list collection using an array collection.
	var list = col.List[int64](array)
	fmt.Println(list)

	// Create a new catalog collection from a map collection.
	var catalog = col.Catalog[string, int64](map_)
	catalog.SetValue("delta", 4)
	catalog.SortValues()
	fmt.Println(catalog)

	// Iterate through the catalog associations.
	var iterator = catalog.GetIterator()
	for iterator.HasNext() {
		var association = iterator.GetNext()
		fmt.Println(association.GetKey(), association.GetValue())
	}
	fmt.Println()

	// Create a new set collection from the keys in a catalog collection.
	var set = col.Set[string](catalog.GetKeys())
	fmt.Println(set)

	// Create a new stack collection with a capacity of 4 from a list collection.
	var stack = col.Stack[int64](4, list)
	fmt.Println(stack)

	// Create a new queue collection with a capacity of 5 from a set collection.
	var queue = col.Queue[string](notation, 5, set)
	fmt.Println(queue)
}
```
The resulting output is:
```
[1, 2, 3](Array)

["gamma": 3, "alpha": 1, "beta": 2](Map)

[
    1
    2
    3
](List)

[
    "alpha": 1
    "beta": 2
    "delta": 4
    "gamma": 3
](Catalog)

alpha 1
beta 2
delta 4
gamma 3

[
    "alpha"
    "beta"
    "delta"
    "gamma"
](Set)

[
    1
    2
    3
](Stack)

[
    "alpha"
    "beta"
    "delta"
    "gamma"
](Queue)
```
[Try it out in the Go Playground...](https://go.dev/play/p/oP2hTRloPUi)
