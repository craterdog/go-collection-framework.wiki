<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A list is a collection that preserves the order of the values as they are added
and manipulated. Lists can be sorted by value using either the default (natural)
ranking function or a custom ranking function that is passed into the sort
request.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Lists.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of lists.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the List class.
	var List = col.List[string]()

	// Create a new List using an array to initialize it.
	var list = List.FromArray([]string{"bar", "foo", "bax"})
	fmt.Println("The initialized List:", list)

	// Add some more values to the List.
	list.AppendValue("fuz")
	list.AppendValue("box")
	fmt.Println("The augmented List:", list)

	// Change a value in the List.
	list.SetValue(2, "foz")
	fmt.Println("The updated List:", list)

	// Insert a new value at the beginning of the List (slot 0).
	list.InsertValue(0, "bax")
	fmt.Println("The updated List:", list)

	// Sort the values in the List.
	list.SortValues()
	fmt.Println("The sorted List:", list)

	// Randomly shuffle the values in the List.
	list.ShuffleValues()
	fmt.Println("The shuffled List:", list)

	// Remove a value from the List.
	list.RemoveValue(4)
	fmt.Println("The shortened List:", list)

	// Remove all values from the List.
	list.RemoveAll()
	fmt.Println("The empty List:", list)
}
```
The resulting output is:
```
The initialized List: [
    "bar"
    "foo"
    "bax"
](List)

The augmented List: [
    "bar"
    "foo"
    "bax"
    "fuz"
    "box"
](List)

The updated List: [
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](List)

The updated List: [
    "bax"
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](List)

The sorted List: [
    "bar"
    "bax"
    "bax"
    "box"
    "foz"
    "fuz"
](List)

The shuffled List: [
    "fuz"
    "bax"
    "foz"
    "bar"
    "bax"
    "box"
](List)

The shortened List: [
    "fuz"
    "bax"
    "foz"
    "bax"
    "box"
](List)

The empty List: [ ](List)
```
[Try it out in the Go Playground...](https://go.dev/play/p/Si8-M5hKjEY)
