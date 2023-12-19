<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Overview
A parser is an agent that operates on an array of bytes and produces the
corresponding collection.  The byte array must contain the string defining the
collection using Crater Dog Collection Notation™ (CDCN) defined
[here](https://github.com/craterdog/go-collection-framework/blob/main/v3/cdcn.cdsn).

![Parsers](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Parsers.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of parser agents.

```go
package main

import (
	fmt "fmt"

	col "github.com/craterdog/go-collection-framework/v3"
)

var source = []byte(`[
    "boolean": true
    "unsigned": 0xa
    "integer": 42
    "float": 0.125
    "complex": (3.0-4.0i)
    "rune": '☺'
    "string": "Hello World!"
    "array": [
        1
        2
        3
    ](array)
    "map": [
        "beta": 2
        "gamma": 3
        "alpha": 1
    ](map)
](Catalog)
`)

func main() {
	var collection = col.Parser().ParseCollection(source)
	fmt.Println(collection)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/Dbug6FTfJT_o)
