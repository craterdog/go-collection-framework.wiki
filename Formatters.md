<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A `Formatter` is an agent that operates on a single value, or a sequence of
values.  It produces that canonical string form for the value as defined in the
Crater Dog Syntax Notation™ (CDSN) file located
[here](https://github.com/craterdog/go-collection-framework/blob/main/v3/cdcn.cdsn).

![Formatters](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Formatters.jpg)

An optional maximum depth can be specified that limits the number of levels of a
hierarchical structure that will be formatted.  When the number of levels exceeds
the maximum depth the rest of the levels are replaced with "...".  The default
maximum depth is 8 levels.

There are two ways to use a `Formatter`:

A `Formatter` can be instantiated with a specified maximum depth and then used
multiple times to format different values.
```go
	var formatter = col.Formatter().WithSpecificDepth(4)
	var valueSource = formatter.FormatValue(value)
	var collectionSource = formatter.FormatCollection(collection)
```

Or, class functions can be called directly on the `Formatter` class namespace
which create and use a default `Formatter` instance for each call.
```go
	var source = col.Formatter().FormatCollection(collection)
```

In either case, a call to retrieve the `Formatter()` class namespace must be
created first.

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of `Formatter` agents.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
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
	// Retrieve the namespace for the Array class.
	var Array = col.Array[any]()

	// Create an Array of the "zero" values.
	var collection = Array.FromArray([]any{v1, v2, v3, v4, v5, v6, v7, v8, v9})

	// Print the Array using the canonical CDCN format.
	var source = col.Formatter().FormatCollection(collection)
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
](Array)
```
[Try it out in the Go Playground...](https://go.dev/play/p/G0ntIuUcr5o)
