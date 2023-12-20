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
	// Retrieve the namespace for the Map class.
	var Map = col.Map[string, int]()

	// Create a new wrapped Map.
	var map_ = Map.FromMap(map[string]int{
		"foo": 1,
		"bar": 2,
	})
	fmt.Println("The initial Map is:", map_)

	// Add a new Association.
	map_.SetValue("baz", 3)
	fmt.Println("The augmented Map is now:", map_)

	// Retrieve a couple values.
	var one = map_.GetValue("foo")
	fmt.Println("The \"foo\" value is:", one)
	var three = map_.GetValue("baz")
	fmt.Println("The \"baz\" value is:", three)

	// Change the value of an Association.
	map_.SetValue("bar", 42)
	var answer = map_.GetValue("bar")
	fmt.Println("The \"bar\" value is now:", answer)
	fmt.Println("The updated Map is:", map_)

	// Remove an Association.
	map_.RemoveValue("baz")
	fmt.Println("The smaller Map is:", map_)

	// Empty the Map.
	map_.RemoveAll()
	fmt.Println("The empty Map is:", map_)
}
```
The resulting output is:
```
The initial Map is: [
    "foo": 1
    "bar": 2
](Map)

The augmented Map is now: [
    "bar": 2
    "foo": 1
    "baz": 3
](Map)

The "foo" value is: 1
The "baz" value is: 3
The "bar" value is now: 42
The updated Map is: [
    "bar": 42
    "foo": 1
    "baz": 3
](Map)

The smaller Map is: [
    "bar": 42
    "foo": 1
](Map)

The empty Map is: [:](Map)
```
[Try it out in the Go Playground...](https://go.dev/play/p/HFWjkAMoVcc)
