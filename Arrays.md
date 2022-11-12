<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An array is a type that adds the relevant collection interfaces to the native
Go array type.

![UML Diagram](docs/images/Arrays.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of arrays.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework"
)

func main() {
	var array = col.Array([]string{"foo", "bar", "baz"})
	fmt.Println("The array is", array)

	var first = array.GetValue(1)
	fmt.Println("The first value is", first)
	var last = array.GetValue(-1)
	fmt.Println("The last value is", last)

	list.SetValue(2, "fuz")
	var second = list.GetValue(2)
	fmt.Println("The second value is now", second)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/Id7_9VrOGxi)
