<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An map is a type that adds the relevant collection interfaces to the native
Go map type.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Maps.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of maps.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Create a new wrapped map.
	var m = col.Map[string, int]().FromMap(map[string]int{
		"foo": 1,
		"bar": 2,
	})
	fmt.Println("The map is:", m)

	// Add a new association.
	m.SetValue("baz", 3)
	fmt.Println("The map is now:", m)

	// Retrieve a couple values.
	var one = m.GetValue("foo")
	fmt.Println("The \"foo\" value is:", one)
	var three = m.GetValue("baz")
	fmt.Println("The \"baz\" value is:", three)

	// Change the value of one of the associations.
	m.SetValue("bar", 42)
	var answer = m.GetValue("bar")
	fmt.Println("The \"bar\" value is now:", answer)
	fmt.Println("The map is now:", m)

	// Remove one of the associations.
	m.RemoveValue("baz")
	fmt.Println("The map is now:", m)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/JRh4ugrjGyJ)
