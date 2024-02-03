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
	not "github.com/craterdog/go-collection-framework/v3/cdcn"
)

func main() {
	// Retrieve references to the classes.
	var Catalog = col.Catalog[string, int64]()
	var Notation = not.Notation()

	// Create a new catalog using a CDCN formatted string to initialize it.
	var notation = Notation.Make()
	var catalog = Catalog.MakeFromSource(`[
    "foo": 1
    "bar": 2
    "baz": 3
](Catalog)`, notation)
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
	fmt.Println("The reversed catalog:", catalog)

	// Retrieve a value from the catalog.
	var value = catalog.GetValue("bar")
	fmt.Println("The value for the \"bar\" key is", value)

	// Remove a value from the catalog.
	value = catalog.RemoveValue("foo")
	fmt.Println("The smaller catalog:", catalog)

	// Change an existing value in the catalog.
	catalog.SetValue("baz", 5)
	fmt.Println("The updated catalog:", catalog)
}
```
The resulting output is:
```
The initialized catalog: [
    "foo": 1
    "bar": 2
    "baz": 3
](Catalog)
The updated catalog: [
    "foo": 1
    "bar": 2
    "baz": 3
    "fuz": 4
](Catalog)
The sorted catalog: [
    "bar": 2
    "baz": 3
    "foo": 1
    "fuz": 4
](Catalog)
The keys for the catalog: [
    "bar"
    "baz"
    "foo"
    "fuz"
](List)
The reversed catalog: [
    "fuz": 4
    "foo": 1
    "baz": 3
    "bar": 2
](Catalog)
The value for the "bar" key is 2
The smaller catalog: [
    "fuz": 4
    "baz": 3
    "bar": 2
](Catalog)
The updated catalog: [
    "fuz": 4
    "baz": 5
    "bar": 2
](Catalog)
```
[Try it out in the Go Playground...](https://go.dev/play/p/rHHS89GOaN1)
