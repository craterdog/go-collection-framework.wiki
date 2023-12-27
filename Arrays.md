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

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the array class.
	var Array = col.ArrayClass[string]()

	// Create a new wrapped array.
	var array = Array.FromArray([]string{"foo", "bar", "baz"})
	fmt.Println("The array is:", array)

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

	// Sort the values in the array.
	array.SortValues()
	fmt.Println("The sorted array is:", array)
}
```
The resulting output is:
```
The array is: [
    "foo"
    "bar"
    "baz"
](Array)
The first value is: foo
The last value is: baz
The second value is now: fuz
The updated array is: [
    "foo"
    "fuz"
    "baz"
](Array)
The sorted array is: [
    "baz"
    "foo"
    "fuz"
](Array)
```
[Try it out in the Go Playground...](https://go.dev/play/p/B8O5WdIu9JW)
