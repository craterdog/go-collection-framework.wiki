<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
A set is a collection that automatically orders its values using the native
ordering function or a custom ordering function that is specified in the
constructor. Sets don't allow duplicate values and they support the common
logical operations.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Set%20Class%20Model.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of sets.

```go
package main

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v5"
)

func main() {
	// Create two sets with overlapping values using the universal constructor.
	var set1 = col.Set[string]([]string{"alpha", "beta", "gamma"})
	fmt.Println("The first set is:", set1)
	var set2 = col.Set[string](`[
    "beta"
    "gamma"
    "delta"
](Set)`)
	fmt.Println("The second set is:", set2)

	// Find the logical union of the two sets.
	var Set = set1.GetClass()
	fmt.Println("The union of the two sets is:", Set.Or(set1, set2))

	// Find the logical difference between the two sets.
	fmt.Println("The first set minus the second set is:", Set.Sans(set1, set2))

	// Find the logical intersection of the two sets.
	fmt.Println("The intersection of the two sets is:", Set.And(set1, set2))

	// Find the logical exclusion of the two sets.
	fmt.Println("The exclusion of the two sets is:", Set.Xor(set1, set2))

	// Add an existing value to the first set.
	set1.AddValue("beta")
	fmt.Println("Adding an existing value to a set does not change it:", set1)
}
```
The resulting output is:
```
The first set is: [
    "alpha"
    "beta"
    "gamma"
](Set)

The second set is: [
    "beta"
    "delta"
    "gamma"
](Set)

The union of the two sets is: [
    "alpha"
    "beta"
    "delta"
    "gamma"
](Set)

The first set minus the second set is: ["alpha"](Set)

The intersection of the two sets is: [
    "beta"
    "gamma"
](Set)

The exclusion of the two sets is: [
    "alpha"
    "delta"
](Set)

Adding an existing value to a set does not change it: [
    "alpha"
    "beta"
    "gamma"
](Set)
```
[Try it out in the Go Playground...](https://go.dev/play/p/9YtmiP03cnd)
