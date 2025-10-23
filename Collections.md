<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Higher level programming tasks often involve _sequences_ of values. The
`collection` package provides a simple set of Go based collection types that can
be used to address these needs:
 * `Catalog[K, V]` (a _deterministic_ sortable map of key-value associations)
 * `List[V]` (a sortable list of values)
 * `Set[V]` (an ordered set of unique values)
 * `Stack[V]` (a LIFO)
 * `Queue[V]` (a blocking shared FIFO)

The collection types are more intuitive and easier to use than the low level
intrinsic Go `array`, `slice` and `map` types.  Each collection type implements
the Go `Stringer` interface making logging and debugging easier.  They do this
using the formatting functions defined in the
[go-missing-utilities](https://github.com/craterdog/go-missing-utilities/wiki)
module.

Each collection type also allows the [traversal](Iterators) of its values.

![Sequence](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Sequence.jpg)

### Ordinal Based Indexing
One could argue that _cardinal_ (quantitative: 0, 1, 2, etc.) based indices
might possibly have made sense 70 years ago when assembly languages were mapping
directly to memory locations that included index offset _amounts_. We would
argue, however, that even back then for programming languages it would have made
more sense to use _ordinal_ (positional: "first", "second", etc.) based indices
and reserved the value 0 for an invalid index instead of -1. Alas, that is all
"water under the bridge" as they say...

Regardless of where you stand on this debate, we think you will find our
approach to indexing very intuitive and easy to use.

![Indices](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Indices.jpg)

The various interfaces for the collection types provided by this framework
support both _positive_ and _negative_ indices. And since they are ordinal
based, the positive and negative indices are symmetrical. You can use an index
of 1 to access the _first_ value in a sequence and -1 to access the _last_
value.  The values can also be accessed sequentially using an `Iterator[V]`.

### Choosing a Collection Type
The following flowchart helps you determine which type of collection will best
suit your programming needs.

![Flow Chart](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/FlowChart.jpg)

To view the details of a particular collection type click on links listed in the
side bar in the upper right corner [↗️](Home) of this page.

### UML Class Model
The following UML diagram shows the `ClassLike` interfaces defined for the
collection classes.

![UML Class Model](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/CollectionClassModel.jpg)

