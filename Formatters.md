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

var v1 bool = true
var v2 uint = 0xa
var v3 int = 42
var v4 float64 = 0.125
var v5 complex128 = 3 - 4i
var v6 rune = '☺'
var v7 string = "Hello World!"
var v8 = []int{1, 2, 3}
var v9 = map[string]int{"alpha": 1, "beta": 2, "gamma": 3}

func main() {
	var catalog = col.Catalog[string, any]().Empty()
	catalog.SetValue("boolean", v1)
	catalog.SetValue("unsigned", v2)
	catalog.SetValue("integer", v3)
	catalog.SetValue("float", v4)
	catalog.SetValue("complex", v5)
	catalog.SetValue("rune", v6)
	catalog.SetValue("string", v7)
	catalog.SetValue("array", v8)
	catalog.SetValue("map", v9)
	fmt.Println(catalog)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/yYSlVUUojNL)
