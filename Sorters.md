<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A `Sorter[Value]` is an agent that can be used to reorder the values in an
intrinsic Go array.  The agent sorts the values in place using an iterative
merge sort along with a ranking function associated with the sorter.  The
algorithm is documented
[here](https://en.wikipedia.org/wiki/Merge_sort#Bottom-up_implementation).

This iterative approach saves on memory allocation by swapping between two Go
arrays of the same size rather than allocating new Go arrays for each sub-array.
This results in stable O[nlog(n)] time and O[n] space performance.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/AgentClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of `Sorter[Value]` agents.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v8"
)

func main() {
	// Create a sorter with the default (natural) ranker.
	var sorter = fra.Sorter[string]()

	// Create an array.
	var array = []string{
		"alpha",
		"beta",
		"gamma",
		"delta",
	}
	fmt.Println("The initial ordering of the values:", array)
	fmt.Println()

	// Sort the values in alphabetical order.
	sorter.SortValues(array)
	fmt.Println("The values in alphabetical order:", array)
	fmt.Println()

	// Sort the values in reverse order.
	sorter.ReverseValues(array)
	fmt.Println("The values in reverse order:", array)
	fmt.Println()

	// Shuffle the order of the values.
	sorter.ShuffleValues(array)
	fmt.Println("The values in random order:", array)
	fmt.Println()

	// Sort the values with a custom ranking function.
	sorter = fra.SorterWithRanker[string](
		func(first, second string) fra.Rank {
			switch {
			case first < second:
				return fra.GreaterRank
			case first > second:
				return fra.LesserRank
			default:
				return fra.EqualRank
			}
		},
	)
	sorter.SortValues(array)
	fmt.Println("The values in custom order:", array)
	fmt.Println()
}
```
The resulting output is:
```
The initial ordering of the values: [alpha beta gamma delta]

The values in alphabetical order: [alpha beta delta gamma]

The values in reverse order: [gamma delta beta alpha]

The values in random order: [beta alpha delta gamma]

The values in custom order: [gamma delta beta alpha]

```
⚠️  Note that the order of the shuffled array may not match the example output.

[Try it out in the Go Playground...](https://go.dev/play/p/Ey2k3ESAhL7)
