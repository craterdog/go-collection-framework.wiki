<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
An array is a type that adds the relevant collection interfaces to the native
Go array type.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Arrays.jpg)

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
	// Create a new wrapped array.
	var array = col.Array[string]([]string{"foo", "bar", "baz"})
	fmt.Println("The array is:", array)

	// Verify that the array contains "bar".
	fmt.Println("The array contains bar?", array.ContainsValue("bar"))

	// Retrieve the first value in the array.
	var first = array.GetValue(1)
	fmt.Println("The first value is:", first)

	// Retrieve the last value in the array using negative indexing.
	var last = array.GetValue(-1)
	fmt.Println("The last value is:", last)

	// Set the second value in the array to a new value.
	array.SetValue(2, "fuz")
	var second = array.GetValue(2)
	fmt.Println("The second value is now:", second)
	fmt.Println("The updated array is:", array)

	// Verify that the array no longer contains "bar".
	fmt.Println("The array contains bar?", array.ContainsValue("bar"))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/WIpe9wNW29W)
