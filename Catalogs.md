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
	// Retrieve the namespace for the Catalog class.
	var Catalog = col.Catalog[string, int64]()

	// Create a new Catalog using a CDCN formatted string to initialize it.
	var catalog = Catalog.FromString(`[
    "foo": 1
    "bar": 2
    "baz": 3
](Catalog)
`)
	fmt.Println("The initialized Catalog:", catalog)

	// Add a new Association to the Catalog.
	catalog.SetValue("fuz", 4)
	fmt.Println("The updated Catalog:", catalog)

	// Sort the Associations in the Catalog by key.
	catalog.SortValues()
	fmt.Println("The sorted Catalog:", catalog)

	// List the keys for the Catalog.
	var keys = catalog.GetKeys()
	fmt.Println("The keys for the Catalog:", keys)

	catalog.ReverseValues()
	fmt.Println("The reveresed Catalog:", catalog)

	// Retrieve a value from the Catalog.
	var value = catalog.GetValue("bar")
	fmt.Println("The value for the \"bar\" key is", value)

	// Remove a value from the Catalog.
	value = catalog.RemoveValue("foo")
	fmt.Println("The smaller Catalog:", catalog)

	// Change an existing value in the Catalog.
	catalog.SetValue("baz", 5)
	fmt.Println("The updated Catalog:", catalog)
}
```
The resulting output is:
```
The initialized Catalog: [
    "foo": 1
    "bar": 2
    "baz": 3
](Catalog)

The updated Catalog: [
    "foo": 1
    "bar": 2
    "baz": 3
    "fuz": 4
](Catalog)

The sorted Catalog: [
    "bar": 2
    "baz": 3
    "foo": 1
    "fuz": 4
](Catalog)

The keys for the Catalog: [
    "bar"
    "baz"
    "foo"
    "fuz"
](List)

The reveresed Catalog: [
    "fuz": 4
    "foo": 1
    "baz": 3
    "bar": 2
](Catalog)

The value for the "bar" key is 2
The smaller Catalog: [
    "fuz": 4
    "baz": 3
    "bar": 2
](Catalog)

The updated Catalog: [
    "fuz": 4
    "baz": 5
    "bar": 2
](Catalog)
```
[Try it out in the Go Playground...](https://go.dev/play/p/Ohjsv2ELnsV)
