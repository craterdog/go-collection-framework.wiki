<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
The Go Collections can be imported and exported using Crater Dog Collection
Notation™ (CDCN) which is documented in a language grammar file located
[here](https://github.com/craterdog/go-collection-framework/blob/main/v3/cdcn.cdsn).
This allows the state of any collection to be saved in a file or database.

![Notations](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Notations.jpg)

Other notations like XML and JSON are possible as well, but have not yet been
implemented in this release of the Go Collection Framework.

When exporting (formatting) a collection, the `CDCN` agent can be configured
with an optional maximum depth which limits the number of levels of the
hierarchical structure that will be formatted.  When the number of levels
exceeds the maximum depth the rest of the levels are replaced with "...".  The
default maximum depth is 8 levels.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of a `CDCN` notation agent to export the state of a collection.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v3"
	not "github.com/craterdog/go-collection-framework/v3/cdcn"
)

// Define "zero" values for each primitive Go type.
var v1 bool
var v2 uint
var v3 int
var v4 float64
var v5 complex128
var v6 rune
var v7 string
var v8 []string
var v9 map[string]int

func main() {
	// Retrieve the class references.
	var List = col.List[any]()
	var Notation = not.Notation()

	// Create a list of the "zero" values.
	var collection = List.MakeFromArray([]any{v1, v2, v3, v4, v5, v6, v7, v8, v9})

	// Print the list using the canonical CDCN format.
	var notation = Notation.Make()
	var source = notation.FormatCollection(collection)
	fmt.Println(source)
}
```
The resulting output in Crater Dog Collection Notation™ (CDCN) is:
```
[
    false
    0x0
    0
    0.0
    (0.0+0.0i)
    '\x00'
    ""
    [ ](array)
    [:](map)
](List)
```
[Try it out in the Go Playground...](https://go.dev/play/p/aZMXs7cbfNi)

Here is another short example that demonstrates importing the state of a
collection using a `CDCN` agent.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v3"
	not "github.com/craterdog/go-collection-framework/v3/cdcn"
)

// Define the source string for a catalog collection containing all the Go primitive types.
var source = `[
    "boolean": true
    "unsigned": 0xa
    "integer": 42
    "float": 0.125
    "complex": (3.0-4.0i)
    "rune": '☺'
    "string": "Hello World!"
    "array": [
        1
        2
        3
    ](array)
    "map": [
        "alpha": 1
        "beta": 2
        "gamma": 3
    ](map)
](Catalog)`

func main() {
	// Retrieve a reference to the notation class.
	var Notation = not.Notation()

	// Parse the source string containing the CDCN for the catalog.
	var notation = Notation.Make()
	var collection = notation.ParseSource(source)

	// Print back out the formatted CDCN string for the catalog and see if they match.
	fmt.Println(collection)
}
```
The resulting output is:
```
[
    "boolean": true
    "unsigned": 0xa
    "integer": 42
    "float": 0.125
    "complex": (3.0-4.0i)
    "rune": '☺'
    "string": "Hello World!"
    "array": [
        1
        2
        3
    ](array)
    "map": [
        "beta": 2
        "gamma": 3
        "alpha": 1
    ](map)
](Catalog)
```
The output string does in fact _nearly_ match the inputted source string.  The
only possible difference is in the ordering of the Associations in the map.  The
Go primitive `map` datatype randomizes the order of its Associations.  The
collection framework `Catalog[Key, Value]` class does not have this problem.
Its Associations are maintained in the order that they were added to the
`Catalog[Key, Value]` and can be sorted using any sorting function as well.

[Try it out in the Go Playground...](https://go.dev/play/p/RF10QiJlte1)
