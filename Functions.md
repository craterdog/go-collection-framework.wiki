<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
The top-level `module` package promotes the abstract types, class constructors,
and class functions from the `collection` and `agent` sub-packages.  Each
top-level function is provided as a convenience and simply delegates to its
corresponding function defined within the one of the sub-packages.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Package%20Model.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of the class constructors and a few of the instance methods.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v7"
)

func main() {
	// Create a new empty list collection.
	var list = fra.List[string]()
	fmt.Println(list)
	fmt.Println()

	// Create a new list collection using an intrinsic Go array of values.
	list = fra.ListFromArray[string](
		[]string{"Hello", "World"},
	)
	fmt.Println(list)
	fmt.Println()

	// Create a new empty catalog collection.
	var catalog = fra.Catalog[string, int64]()
	fmt.Println(catalog)
	fmt.Println()

	// Create a new catalog collection from a map collection.
	catalog = fra.CatalogFromMap[string, int64](
		map[string]int64{
			"alpha": 1,
			"beta":  2,
			"gamma": 3,
		},
	)
	fmt.Println(catalog)
	fmt.Println()

	// Create a list of associations from the catalog.
	var associations = fra.ListFromArray(catalog.AsArray())
	fmt.Println(associations)
	fmt.Println()

	// Create a catalog from a sequence of associations.
	catalog = fra.CatalogFromSequence[string, int64](associations)
	catalog.SetValue("delta", 4)
	catalog.SortValues()
	fmt.Println(catalog)
	fmt.Println()

	// Iterate through the catalog associations.
	var iterator = catalog.GetIterator()
	for iterator.HasNext() {
		var association = iterator.GetNext()
		fmt.Println(association)
	}
	fmt.Println()

	// Create a new list collection using a sequence of catalog keys.
	list = fra.ListFromSequence[string](catalog.GetKeys())
	fmt.Println(list)
	fmt.Println()

	// Create a new empty set collection.
	var set = fra.Set[string]()
	fmt.Println(set)
	fmt.Println()

	// Create a new set collection from an intrinsic Go array of values.
	set = fra.SetFromArray[string](
		[]string{"c", "a", "b"},
	)
	fmt.Println(set)
	fmt.Println()

	// Create a new set collection from the keys in a catalog collection.
	set = fra.SetFromSequence[string](catalog.GetKeys())
	fmt.Println(set)
	fmt.Println()

	// Create a new empty stack collection with a capacity of 4.
	var stack = fra.StackWithCapacity[string](4)
	fmt.Println(stack)
	fmt.Println()

	// Create a new stack collection from a list collection.
	stack = fra.StackFromSequence[string](list)
	fmt.Println(stack)
	fmt.Println()

	// Create a new empty queue collection with a capacity of 5.
	var queue = fra.QueueWithCapacity[string](5)
	fmt.Println(queue)
	fmt.Println()

	// Create a new queue collection from a set collection.
	queue = fra.QueueFromSequence[string](set)
	fmt.Println(queue)
	fmt.Println()
}
```
The resulting output is:
```
&[ ](*list_[string])

&[
    "Hello"
    "World"
](*list_[string])

&[:](*catalog_[string,int64])

&[
    "alpha": 1
    "beta": 2
    "gamma": 3
](*catalog_[string,int64])

&[
    &[
        Class: AssociationClassLike[string,int64]
        Key: "alpha"
        Value: 1
    ](*association_[string,int64])
    &[
        Class: AssociationClassLike[string,int64]
        Key: "beta"
        Value: 2
    ](*association_[string,int64])
    &[
        Class: AssociationClassLike[string,int64]
        Key: "gamma"
        Value: 3
    ](*association_[string,int64])
](*list_[github.com/craterdog/go-collection-framework/v7/collection.AssociationLike[string,int64]])

&[
    "alpha": 1
    "beta": 2
    "delta": 4
    "gamma": 3
](*catalog_[string,int64])

"alpha": 1
"beta": 2
"delta": 4
"gamma": 3

&[
    "alpha"
    "beta"
    "delta"
    "gamma"
](*list_[string])

&[ ](*set_[string])

&[
    "a"
    "b"
    "c"
](*set_[string])

&[
    "alpha"
    "beta"
    "delta"
    "gamma"
](*set_[string])

&[ ](*stack_[string])

&[
    "alpha"
    "beta"
    "delta"
    "gamma"
](*stack_[string])

&[ ](*queue_[string])

&[
    "alpha"
    "beta"
    "delta"
    "gamma"
](*queue_[string])
```
[Try it out in the Go Playground...](https://go.dev/play/p/n5d_5D22lmT)
