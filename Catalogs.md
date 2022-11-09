<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A catalog is a collection of key-value pairs called _attributes_ that preserves
the order of the attributes as they are added and manipulated. Catalogs can be
sorted by key using an item ranking function that is passed into the sort
request.

![UML Diagram](docs/images/Catalogs.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of catalogs.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var catalog = col.Catalog[string, int]()
	catalog.SetValue("answer", 42)
	catalog.SetValue("prime", 17)
	catalog.SetValue("one", 1)

	var answer = catalog.GetValue("answer")
	fmt.Println("The answer to the ultimate question is", answer)

	var keys = catalog.GetKeys().AsArray()
	fmt.Println("The unsorted keys are", keys)

	catalog.SortAssociations()
	keys = catalog.GetKeys().AsArray()
	fmt.Println("The sorted keys are", keys)

	catalog.ReverseAssociations()
	fmt.Println("The reversed associations are:")
	var iterator = col.Iterator[col.AssociationLike[string, int]](catalog)
	for iterator.HasNext() {
		var association = iterator.GetNext()
		var key = association.GetKey()
		var value = association.GetValue()
		fmt.Printf("    key: %v, and value: %v\n", key, value)
	}

	fmt.Println("\nRemoving one value...")
	catalog.RemoveValue("one")
	var size = catalog.GetSize()
	fmt.Println("The new size of the catalog is", size)

	catalog.SetValue("prime", 5)
	var prime = catalog.GetValue("prime")
	fmt.Println("The new prime number is", prime)

	catalog.RemoveAll()
	var isEmpty = catalog.IsEmpty()
	fmt.Println("The catalog is now empty:", isEmpty)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/LBLrOSr5RJO)
