<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A `Collator[Value]` is an agent that can be used to compare two generic values
for equality or ranking order.  The collator may be configured to limit
recursive comparisions to a specific maximum depth.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Agent%20Class%20Model.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of `Collator[Value]` agents.

```go
package main

import (
	fmt "fmt"
	fra "github.com/craterdog/go-collection-framework/v5"
)

func main() {
	// Create a collator with the default maximum depth.
	var collator = fra.Collator[any]()

	// Collate two strings.
	var s1 = "first"
	var s2 = "second"
	fmt.Println(
		"The first and second strings are equal:",
		collator.CompareValues(s1, s2),
	)
	fmt.Println(
		"The first string is ranked before the second strings:",
		collator.RankValues(s1, s2) == fra.LesserRank,
	)
	fmt.Println()

	// Collate two arrays.
	var a1 = []int{1, 2, 3}
	var a2 = []int{1, 3, 2}
	fmt.Println(
		"The first and second arrays are equal:",
		collator.CompareValues(a1, a2),
	)
	fmt.Println(
		"The first array is ranked before the second array:",
		collator.RankValues(a1, a2) == fra.LesserRank,
	)
	fmt.Println()
}
```
The resulting output is:
```
The first and second strings are equal: false
The first string is ranked before the second strings: true

The first and second arrays are equal: false
The first array is ranked before the second array: true

```

[Try it out in the Go Playground...](https://go.dev/play/p/Cllp76Dxtif)
