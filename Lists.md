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
	// Retrieve the namespace for the list class.
	var List = col.ListClass[string]()

	// Create a new list using an array to initialize it.
	var list = List.FromArray([]string{"bar", "foo", "bax"})
	fmt.Println("The initialized list:", list)

	// Add some more values to the list.
	list.AppendValue("fuz")
	list.AppendValue("box")
	fmt.Println("The augmented list:", list)

	// Change a value in the list.
	list.SetValue(2, "foz")
	fmt.Println("The updated list:", list)

	// Insert a new value at the beginning of the list (slot 0).
	list.InsertValue(0, "bax")
	fmt.Println("The updated list:", list)

	// Sort the values in the list.
	list.SortValues()
	fmt.Println("The sorted list:", list)

	// Randomly shuffle the values in the list.
	list.ShuffleValues()
	fmt.Println("The shuffled list:", list)

	// Remove a value from the list.
	list.RemoveValue(4)
	fmt.Println("The shortened list:", list)

	// Remove all values from the list.
	list.RemoveAll()
	fmt.Println("The empty list:", list)
}
```
The resulting output is:
```
The initialized list: [
    "bar"
    "foo"
    "bax"
](List)
The augmented list: [
    "bar"
    "foo"
    "bax"
    "fuz"
    "box"
](List)
The updated list: [
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](List)
The updated list: [
    "bax"
    "bar"
    "foz"
    "bax"
    "fuz"
    "box"
](List)
The sorted list: [
    "bar"
    "bax"
    "bax"
    "box"
    "foz"
    "fuz"
](List)
The shuffled list: [
    "bax"
    "fuz"
    "bar"
    "box"
    "foz"
    "bax"
](List)
The shortened list: [
    "bax"
    "fuz"
    "bar"
    "foz"
    "bax"
](List)
The empty list: [ ](List)
```
[Try it out in the Go Playground...](https://go.dev/play/p/wepAO-uOQ-X)
