<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
The `agent` package provides classes that help with some of the common tasks
needed by collections:
 * `Iterator[V]` (for traversing sequences of values of type `V`)
 * `Collator[V]` (for ranking two values of type `V`)
 * `Sorter[V]` (for sorting a sequence of values of type `V` using a collator)

Since the collection classes use underlying Go intrinsic `array` data types they
delegate some common tasks to the array manipulation functions defined in the
[go-missing-utilities](https://github.com/craterdog/go-missing-utilities/wiki)
module.

To view the details of a particular agent type click on links listed in the
side bar in the upper right corner [↗️](Home) of this page.

### UML Class Model
The following UML diagram shows the `ClassLike` interfaces defined for the agent
classes.

![UML Class Model](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Agent%20Class%20Model.jpg)

