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
	var array = col.Array[string](3, []string{"foo", "bar"})
	fmt.Println(array)

	// Create a new map collection from a CDCN source string.
	var map_ = col.Map[string, int64](`["alpha": 1, "beta": 2, "gamma": 3](Map)`)
	fmt.Println(map_)

	// Create a new list collection using an explicit notation and a CDCN source string.
	var notation = col.CDCN()
	var list = col.List[int64](notation, "[1, 2, 3](List)")
	fmt.Println(list)

	// Create a new set collection from an array collection.
	var set = col.Set[string](array)
	fmt.Println(set)

	// Create a new catalog collection from a map collection.
	var catalog = col.Catalog[string, int64](map_)
	fmt.Println(catalog)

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
["foo", "bar"](Array)

["beta": 2, "gamma": 3, "alpha": 1](Map)

[
    1
    2
    3
](List)

[
    "bar"
    "foo"
](Set)

[
    "beta": 2
    "gamma": 3
    "alpha": 1
](Catalog)

[
    1
    2
    3
](Stack)

[
    "bar"
    "foo"
](Queue)
```
[Try it out in the Go Playground...](https://go.dev/play/p/8VjltbCgLkc)
