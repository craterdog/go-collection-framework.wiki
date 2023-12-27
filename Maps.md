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
	// Retrieve the namespace for the map class.
	var Map = col.MapClass[string, int]()

	// Create a new wrapped map.
	var map_ = Map.FromMap(map[string]int{
		"foo": 1,
		"bar": 2,
	})
	fmt.Println("The initial map is:", map_)

	// Add a new association.
	map_.SetValue("baz", 3)
	fmt.Println("The augmented map is now:", map_)

	// Retrieve a couple values.
	var one = map_.GetValue("foo")
	fmt.Println("The \"foo\" value is:", one)
	var three = map_.GetValue("baz")
	fmt.Println("The \"baz\" value is:", three)

	// Change the value of an association.
	map_.SetValue("bar", 42)
	var answer = map_.GetValue("bar")
	fmt.Println("The \"bar\" value is now:", answer)
	fmt.Println("The updated map is:", map_)

	// Remove an association.
	map_.RemoveValue("baz")
	fmt.Println("The smaller map is:", map_)

	// Empty the map.
	map_.RemoveAll()
	fmt.Println("The empty map is:", map_)
}
```
The resulting output is:
```
The initial map is: [
    "foo": 1
    "bar": 2
](Map)
The augmented map is now: [
    "foo": 1
    "bar": 2
    "baz": 3
](Map)
The "foo" value is: 1
The "baz" value is: 3
The "bar" value is now: 42
The updated map is: [
    "foo": 1
    "bar": 42
    "baz": 3
](Map)
The smaller map is: [
    "foo": 1
    "bar": 42
](Map)
The empty map is: [:](Map)
```
[Try it out in the Go Playground...](https://go.dev/play/p/ptUIDEuU9i9)
