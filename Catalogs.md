<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A catalog is a collection of key-value pairs called _associations_ that
preserves the order of the associations as they are added and manipulated.
Catalogs can be sorted by key using either the default (natural) ranking
function or a custom ranking function that is passed into the sort request.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/CatalogClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of catalogs.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v8"
)

func main() {
	// Create a new catalog from a map.
	var catalog = fra.CatalogFromMap[string, int64](
		map[string]int64{
			"foo": 1,
			"bar": 2,
			"baz": 3,
		},
	)
	fmt.Println("The initialized catalog:", catalog)
	fmt.Println()

	// Add a new association to the catalog.
	catalog.SetValue("fuz", 4)
	fmt.Println("The updated catalog:", catalog)
	fmt.Println()

	// Sort the associations in the catalog by key.
	catalog.SortValues()
	fmt.Println("The sorted catalog:", catalog)
	fmt.Println()

	// List the keys for the catalog.
	var keys = catalog.GetKeys()
	fmt.Println("The keys for the catalog:", keys)
	fmt.Println()

	catalog.ReverseValues()
	fmt.Println("The reversed catalog:", catalog)
	fmt.Println()

	// Retrieve a value from the catalog.
	var value = catalog.GetValue("bar")
	fmt.Println("The value for the \"bar\" key is", value)
	fmt.Println()

	// Remove a value from the catalog.
	catalog.RemoveValue("foo")
	fmt.Println("The smaller catalog:", catalog)
	fmt.Println()

	// Change an existing value in the catalog.
	catalog.SetValue("baz", 5)
	fmt.Println("The updated catalog:", catalog)
	fmt.Println()
}
```
The resulting output is:
```
The initialized catalog: &[
    "bar": 2
    "baz": 3
    "foo": 1
](*catalog_[string,int64])

The updated catalog: &[
    "bar": 2
    "baz": 3
    "foo": 1
    "fuz": 4
](*catalog_[string,int64])

The sorted catalog: &[
    "bar": 2
    "baz": 3
    "foo": 1
    "fuz": 4
](*catalog_[string,int64])

The keys for the catalog: &[
    "bar"
    "baz"
    "foo"
    "fuz"
](*list_[string])

The reversed catalog: &[
    "fuz": 4
    "foo": 1
    "baz": 3
    "bar": 2
](*catalog_[string,int64])

The value for the "bar" key is 2

The smaller catalog: &[
    "fuz": 4
    "baz": 3
    "bar": 2
](*catalog_[string,int64])

The updated catalog: &[
    "fuz": 4
    "baz": 5
    "bar": 2
](*catalog_[string,int64])

```
⚠️  Note that because the intrinsic Go `map` data type is nondeterministic the
key-value pairs in a map were sorted before being added to the initial catalog.

[Try it out in the Go Playground...](https://go.dev/play/p/ZUmiAyIgFyb)
