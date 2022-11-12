<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An map is a type that adds the relevant collection interfaces to the native
Go map type.

![UML Diagram](docs/images/Maps.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of maps.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var m = col.Map([string]int{
		"foo": 1,
		"bar": 2,
		"baz": 3,
	})
	fmt.Println("The map is", m)

	var one = m.GetValue("foo")
	fmt.Println("The foo value is", one)
	var three = m.GetValue("baz")
	fmt.Println("The baz value is", three)

	list.SetValue("bar", 42)
	var answer = list.GetValue("bar")
	fmt.Println("The bar value is now", answer)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/Id7_9VrOGxi)
