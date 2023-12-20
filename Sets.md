<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A set is a collection that automatically orders its values using the native
ordering function or a custom ordering function that is specified in the
constructor. Sets don't allow duplicate values and they support the common
logical operations.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Sets.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of sets.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

func main() {
	// Retrieve the namespace for the Set class.
	var Set = col.Set[string]()

	// Create two Sets with overlapping values.
	var set1 = Set.FromArray([]string{"alpha", "beta", "gamma"})
	fmt.Println("The first Set is:", set1)
	var set2 = Set.FromString(`[
    "beta"
    "gamma"
    "delta"
](Set)
`)
	fmt.Println("The second Set is:", set2)

	// Find the logical union of the two Sets.
	fmt.Println("The union of the two Sets is:", Set.Or(set1, set2))

	// Find the logical difference between the two Sets.
	fmt.Println("The first Set minus the second Set is:", Set.Sans(set1, set2))

	// Find the logical intersection of the two Sets.
	fmt.Println("The intersection of the two Sets is:", Set.And(set1, set2))

	// Find the logical exclusion of the two Sets.
	fmt.Println("The exclusion of the two Sets is:", Set.Xor(set1, set2))

	// Add an existing value to the first Set.
	set1.AddValue("beta")
	fmt.Println("Adding an existing value to a Set does not change it:", set1)
}
```
The resulting output is:
```
The first Set is: [
    "alpha"
    "beta"
    "gamma"
](Set)

The second Set is: [
    "beta"
    "delta"
    "gamma"
](Set)

The union of the two Sets is: [
    "alpha"
    "beta"
    "delta"
    "gamma"
](Set)

The first Set minus the second Set is: ["alpha"](Set)

The intersection of the two Sets is: [
    "beta"
    "gamma"
](Set)

The exclusion of the two Sets is: [
    "alpha"
    "delta"
](Set)

Adding an existing value to a Set does not change it: [
    "alpha"
    "beta"
    "gamma"
](Set)
```
[Try it out in the Go Playground...](https://go.dev/play/p/XPsFO9RGmJS)
