<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A `Parser` is an agent that processes an array of bytes representing the string
version of a Go collection and returns the corresponding collection.  The byte
array must contain a string formatted using Crater Dog Collection Notation™
(CDCN) defined
[here](https://github.com/craterdog/go-collection-framework/blob/main/v3/cdcn.cdsn).

![Parsers](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Parsers.jpg)

There are two ways to use a `Parser`:

A `Parser` can be instantiated with a specified source byte array.
```go
	var parser = col.Parser().FromSource(source)
	var collection = parser.ParseCollection()
```

Or, a class function can be called directly on the `Parser` class namespace
which automatically creates and uses a `Parser` instance.
```go
	var collection = col.Parser().ParseCollection(source)
```

In either case, an instance of the `Parser()` class namespace must be created
first, and the instance of the `Parser` itself can only be used to parse a
single source byte array.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of `Parser` agents.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

// Define the source string for a Catalog collection containing all the Go primitive types.
var source = []byte(`[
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
](Catalog)
`)

func main() {
	// Parse the source string containing the CDCN for the Catalog.
	var collection = col.Parser().ParseCollection(source)

	// Print back out the formatted CDCN string for the Catalog and see if they match.
	fmt.Println(collection)
}
```

Here is the output from running this example:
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
        "gamma": 3
        "alpha": 1
        "beta": 2
    ](map)
](Catalog)
```
The output string does in fact _nearly_ match the inputted source string.  The
only difference is in the ordering of the associations in the map.  The Go
primitive `map` datatype randomizes the order of its associations.  The
collection framework `Catalog[Key, Value]` class does not have this problem.
Its associations are maintained in the order that they were added to the
`Catalog[Key, Value]` and can be sorted using any sorting function as well.

[Try it out in the Go Playground...](https://go.dev/play/p/mIZHhypWLEl)
