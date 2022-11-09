<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A set is a collection that automatically orders its values using an ordering
function that is passed in when it is created. Sets don't allow duplicate
values.

![UML Diagram](docs/images/Sets.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of sets.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var colors = []string{"red", "orange", "yellow", "green", "blue", "violet"}
	fmt.Printf("The values to be added to the set are in rainbow order: %v\n", colors)
	set := col.SetFromArray[string](colors)
	var values = set.AsArray()
	fmt.Printf("The values in the set have been sorted: %v\n", values)

	set.AddValue("green")
	values = set.AsArray()
	fmt.Printf("Adding the same value in again does not change anything: %v\n", values)

	set.RemoveAll()
	var isEmpty = set.IsEmpty()
	fmt.Printf("The set is now empty: %v\n", isEmpty)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/W0AQ6DZT0Vu)
