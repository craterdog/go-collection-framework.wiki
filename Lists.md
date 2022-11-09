<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A list is a collection that preserves the order of the values as they are added
and manipulated. Lists can be sorted using a value ranking function that is
passed into the sort request.

![UML Diagram](docs/images/Lists.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of lists.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var list = col.List[int]()
	list.AddValue(1)
	list.AddValue(3)
	list.AddValue(5)

	var values = list.AsArray()
	fmt.Println("The values in the list are", values)

	list.SetValue(2, 17)
	var second = list.GetValue(2)
	fmt.Println("The second value in the list is now", second)

	list.InsertValue(0, 23)
	list.SortValues()
	values = list.AsArray()
	fmt.Println("The sorted values in the list are", values)

	list.ShuffleValues()
	values = list.AsArray()
	fmt.Println("The shuffled values in the list are", values)

	fmt.Println("\nRemoving one value...")
	list.RemoveValue(2)
	var size = list.GetSize()
	fmt.Println("The new size of the list is", size)

	list.RemoveAll()
	var isEmpty = list.IsEmpty()
	fmt.Println("The list is now empty:", isEmpty)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/Id7_9VrOGxi)
