<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A catalog is a collection of key-value pairs called _associations_ that
preserves the order of the associations as they are added and manipulated.
Catalogs can be sorted by key using either the default (natural) ranking
function or a custom ranking function that is passed into the sort request.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Catalogs.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of catalogs.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Wrap a native map with the initial associations.
	var m = col.Map[string, int](map[string]int{
		"foo": 1,
		"bar": 2,
		"baz": 3,
	})
	fmt.Println("The initial map:", m)

	// Create a new catalog using the map to initialize it.
	var catalog = col.CatalogFromSequence[string, int](m)
	fmt.Println("The initialized catalog:", catalog)

	// Add a new association to the catalog.
	catalog.SetValue("fuz", 4)
	fmt.Println("The updated catalog:", catalog)

	// Sort the associations in the catalog by key.
	catalog.SortValues()
	fmt.Println("The sorted catalog:", catalog)

	// List the keys for the catalog.
	var keys = catalog.GetKeys()
	fmt.Println("The keys for the catalog:", keys)

	catalog.ReverseValues()
	fmt.Println("The reveresed catalog:", catalog)

	// Retrieve a value from the catalog.
	var value = catalog.GetValue("bar")
	fmt.Println("The value for the \"bar\" key is", value)

	// Remove a value from the catalog.
	value = catalog.RemoveValue("foo")
	fmt.Println("The updated catalog:", catalog)

	// Change an existing value in the catalog.
	catalog.SetValue("baz", 5)
	fmt.Println("The updated catalog:", catalog)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/bM4O5P86aXo)
