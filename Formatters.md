<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A formatter is an agent that operates on one or more values.  It produces that
canonical string form for the value as defined in the Crater Dog Syntax Notation™
(CDSN) file located
[here](https://github.com/craterdog/go-collection-framework/blob/main/v3/cdcn.cdsn).

![Formatters](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Formatters.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of formatter agents.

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
	var collection = col.Array[any]().FromArray([]any{v1, v2, v3, v4, v5, v6, v7, v8, v9})
	var source = col.Formatter().FormatCollection(collection)
	fmt.Println(source)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/o9F39oCZYa4)
