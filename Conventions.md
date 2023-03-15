<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
This short document contains the coding conventions and idioms used in all
_Crater Dog Technologies™_ (aka "craterdog") Go modules. Since clarity is very
important, each major Go concept is named using a different part of speech:
 * [Type](#Types) names are always **noun** phrases.
 * [Method](#Methods) names are always **verb** phrases.
 * [Interface](#Interfaces) names are always **adjective** phrases.

This simple guide provides some context to any piece of Go code found in a
craterdog repository.

### Modules
The [versioning of modules](https://go.dev/ref/mod#major-version-suffixes)
written with the Go language is _more than a little_ confusing. The files for
the "first" version of a module must be in the module's root directory. Those
files will either be considered version "v1" or "v0" depending on whether or not
the release is stable.

Module versions "v2" and greater require their own corresponding subdirectories
under the module's root directory.  The result is that one ends up with obsolete
files in the root directory with the latest versions in there own subdirectories.
Someone looking at the project for the first time will see the obsolete ones
first which make no sense at all. 

This type of clutter is unacceptable. The folks at Google™ should be very
embarrassed by this design.  It would have made some sense if "v1" could have
its own subdirectory and the "v0" files removed after "v1" was released but
alas...

Nevertheless we must work around this problem, so we have chosen to start each
module at version "v2" thus providing consistency across versions and at the
same time eliminating the clutter.

### Packages
The [Go best practices](https://go.dev/doc/effective_go#package-names) suggest
that we keep package names short so that they are easy to use in our code. The
problem is that the import section can be rather cryptic. Instead, we use longer
descriptive package names and assign each to a short **three** character
variable (usually the first three letters of the package name excluding any
version suffix).  This makes package references in the code terse (but still
recognizable) while making the import section informative. Here is an example:
```go
package elements

import (
	fmt "fmt"
	col "github.com/craterdog/go-collection-framework/v2"
	mat "math"
	cmp "math/cmplx"
	str "strings"
)
```

Notice that for consistency, we even use this convention for package names that
are only three characters long like "fmt". This convention allows that actual
package that is imported to be changed (as when new versions of the package are
are released) over time without having to update the code referencing it.

### Types
Since all types should represent well defined "things" they are named using
noun phrases.

#### Structured Types
A type that contains only _read–writeable_ attributes is structural in nature
and should be made public (Capitalized) and should not define any methods. Its
sole purpose is to represent the structure and give full access to its
attributes. An example of a structural type is the following:

```go
type Association[K any, V any] struct {
	Key K
	Value V
}
```

Note that an encapsulated type may be chosen over a pure structured type even if
read–update access to all attributes is allowed. This leads us to constrained
types.

#### Constrained Types
The constrained type approach allows constraints to be enforced on specific
attributes. For example, the actual implementation of the `Association` type
could be more like this:

```go
// BINDING INTERFACE

// This interface defines the methods supported by all binding types.
// A binding type associates a read-only key with a setable value.
type Binding[K Key, V Value] interface {
	GetKey() K
	GetValue() V
	SetValue(value V)
}

// ASSOCIATION IMPLEMENTATION

// This type defines the structure and methods associated with a key-value
// pair. This type is parameterized as follows:
//   - K is any type of key.
//   - V is any type of value.
type Association[K Key, V Value] struct {
	key   K
	value V
}

// This method returns the key for this association.
func (v *Association[K, V]) GetKey() K {
	return v.key
}

// This method returns the value for this association.
func (v *Association[K, V]) GetValue() V {
	return v.value
}

// This method sets the value of this association to a new value.
func (v *Association[K, V]) SetValue(value V) {
	v.value = value
}
```

To summarize, a `Binding[K, V]` (adjective) `Association[K, V]` (noun) binds a
read–only `key` of type `K` with a setable `value` of type `V`. Since the
attributes are private (lowercase) and stored in a public type `Association`
(Uppercase) the attributes are only accessible via the methods defined in the
`Binding[K, V]` interface. The only problem with constrained types is that the
code that depends on a constrained type is dependent on that concrete type
instead of an abstract interface.

#### Encapsulated Types
To eliminate the concrete dependencies associated with
[constrained types](#Constrained-Types) we can fully encapsulate a type.
A type that fully encapsulates information should not expose its concrete
structure.  This can be done by making both the structure type and its
attributes private (both lowercase) and its methods public (Uppercase). To
this—now private structure type—we add one or more public (Uppercase)
constructor functions that each create an instance of the private structure but
return it via an [abstract type](#Abstract-Types).

An abstract type is an interface that combines a set of other interfaces.
Since an abstract type is an interface we give it a name that is an adjective
describing the set of interfaces defined by this type. For example, the set of
interfaces implemented by all lists is called `ListLike[V]`.

It is easier to understand this concept by looking at a simplified example of a
concrete type that implements the `ListLike[V]` abstract type:

```go
// LIST-LIKE INTERFACE

// This interface consolidates all the interfaces supported by list-like
// collections.
type ListLike[V Value] interface {
	Sequential[V]
	Accessible[V]
	...
}

// LIST IMPLEMENTATION

// This constructor creates a new empty list and returns it via its abstract
// interface.
func List[V Value]() ListLike[V] {
	values := make([]V, 0, 4)
	return &list[V]{values}
}

// This type defines the structure and methods associated with a list of values.
type list[V Value] struct {
	values   []V
}

// SEQUENTIAL INTERFACE

// This method determines whether or not this list is empty.
func (v *list[V]) IsEmpty() bool {
	return len(v.values) == 0
}

// This method returns the number of values contained in this list.
func (v *list[V]) GetSize() int {
	return len(v.values)
}

// This method returns all the values in this list as an array (slice).
func (v *list[V]) AsArray() []V {
	length := len(v.values)
	result := make([]V, length)
	copy(result, v.values)
	return result
}

// ACCESSIBLE INTERFACE
...

```

Notice that everything in the implementation references interfaces rather than
specific concrete types. This means that the only place where a specific type
must be referenced is when creating a new instance of that concrete type. This
approach makes it easy to swap in a new implementation of an abstract type
without changing the interfaces or any code dependent on those interfaces.

For coding conventions associated with interfaces see [Interfaces](#Interfaces).

#### Extended Primitive Types
The Go native types (`int`, `string`, `[]byte`, etc.) can be extended to
support methods while preserving their native type compatibility with the
built–in operations for the Go language. Again it is important to isolate the
implementation of the methods from the code that depends on the extended type.
This can be done in a similar manner to constrained types as follows:

```go
import (
	mat "math"
)

// ANGLE IMPLEMENTATION

type Angle float64

// This method returns the normalized value of this angle.
func (v Angle) AsNormalized() float64 {
	var normalized float64 = float64(v)
	var twoPi = 2.0 * mat.Pi
	if normalized < -twoPi || normalized >= twoPi {
		// Normalize the angle to the range [-2π..2π).
		normalized = mat.Remainder(normalized, twoPi)
	}
	if normalized < 0.0 {
		// Normalize the angle to the range [0..2π).
		normalized = normalized + twoPi
	}
	return normalized
}
```

Notice that there are no constructors with this approach. The extended type must
remain public (Uppercase) so that the standard Go operators continue to work with
instances of the extended type. This also means that there is no way to constrain
the values of the extended type since they are created using casting:

```go
var angle = Angle(8.0)
var normalized = angle.GetNormalized()
```

#### Function Types
The signature of a function can be used as a type. This makes it easy to pass
different implementations of a function as a parameter to another function.
Since all types are named using noun phrases function type names end with the
word "Function". Here are some examples:

```go
// COLLATION FUNCTION TYPES

// This type defines the function signature for any function that can determine
// whether or not two specified values are equal to each other.
type ComparisonFunction func(first any, second any) bool

// This type defines the function signature for any function that can determine
// the relative ordering of two specified values. The result must be one of
// the following:
//   - -1: The first value is less than the second value.
//   - 0: The first value is equal to the second value.
//   - 1: The first value is more than the second value.
type RankingFunction func(first any, second any) int

```

### Methods
Since methods act on instances of types they are named using _verb_ phrases.
This naming convention differs slightly from the recommended
[conventions](https://go.dev/doc/effective_go#Getters) but we think that
clarity and consistency are more important than brevity.

To make it easier to spot the target variable in a method implementation we use
the single character variable name "v" for the target "value" of every method.
Therefore the declaration of each method has the same form:

```go
func (v *targetType) MethodName(...) ... {
	...
}
```

This also makes it easier to use a method from one type as a template when
creating a similar method for a different type. When copying or moving
statements from one method to another there is no need to change the target
variable name.

#### Transformer Methods
A method that transforms the state of an object into a different type of object
is a transformer method. This type of method is most common when transforming a
custom type into a Go primitive type (`int`, `string`, `[]byte`, etc.). The name
of the method begins with "As" followed by the target type. For example:
 * `AsInteger() int`
 * `AsReal() float64`
 * `AsString() string`
 * `AsArray() []V`

#### Getter Methods
A method that returns the value of one of the attributes (or characteristics) of
a structured type is a getter method. The Go naming conventions say not to
include the "Get" in front of the attribute name in the method. But our methods
are verb phrases and leaving off the "Get" would result in a noun phrase which
is reserved for types and variables. Therefore we prefix getter methods with
"Get" followed by the attribute name. For example:
 * `GetSize() int`
 * `GetPath() string`
 * `GetIndex(value V) int`
 * `GetValues(first, last int) []V`

There is also an added benefit to this convention when writing universal
comparison functions using reflection. Types with the same getter methods can be
used to compare two instances of an [encapsulated type](#Encapsulated-Types).

#### Setter Methods
A method that sets the value of one of the attributes of a structured type is a
setter method. Setter methods allow the specified value to be validated prior to
setting the associated attribute. Consistent with the getter methods each setter
method is prefixed with "Set" followed by the attribute name. For example:
 * `SetPath(path string)`
 * `SetPassphrase(oldPhrase, newPhrase []rune)`
 * `SetValues(first, last int, values []V)`

Note that just because a type has a getter method for an attribute doesn't mean
that it necessarily should have a setter method for the same attribute. Some
attributes are designed to be **read–only**. A much less common scenario is for
an attribute to be **update–only**. In this case, there is only a setter and no
getter for the attribute. This would be the case in the second example method
above that updates the value of a passphrase without allowing the value to be
retrieved.

#### Question Methods
A method that determines whether or not something is true is a question method.
A question method generally (though not always) begins with a "to be" verb (i.e.
"Is", "Am", "Are", "Was", "Were", "Been", "Being") followed by the condition
that is being checked. Often question methods are used as the pseudo–getter
method for a boolean attribute.  Here are some examples of question methods:

 * `IsEmpty() bool`
 * `AreReady(orderIds []string) bool`
 * `WasCancelled(process int) bool`
 * `BeingProcessed(task Executable) bool`
 * `HasFailed() bool`
 * `MatchesText(text string) bool`

The last two examples use non–to–be verbs.

#### Action Methods
All other methods should perform some _action_ on the target value. If it is
performing an action that involves more than one value of the target type, it
should be implemented as a library function rather than a method. All action
methods should be named with a verb phrase denoting the action being performed.
Here are some examples of action methods:

 * `AddValue(value V)`
 * `ShuffleValues()`
 * `RemoveTop() V`
 * `EmitToken(token *Token)`

### Interfaces
Since an interface describes only one aspect of a type or function library we
use an _adjective_ phrase to name each interface. This is different from the
approach often used within the Go packages which just adds "er" to the
end of a method name within the interface. In general (not always) an interface
with a single method doesn't make much sense. Some of the Go packages contain
interfaces that are named using _noun_ phrases. But since an interface generally
describes only one aspect of a type an adjective phrase is more appropriate.
This is a departure from the recommended Go
[interface naming conventions](https://go.dev/doc/effective_go#interfaces).

In general the methods associated with a type, and the library functions
associated with a library, can be grouped according to their cohesiveness. A
well designed interface conveys that cohesiveness quickly and concisely.

#### Type Interfaces
One important goal of a type interface is to isolate the code that uses the type
from the implementation details of the type. This allows the developers of the
type to change its implementation without breaking the dependent code. With that
in mind, _a good interface should not depend on anything but native Go types and
other interfaces_. It is also fine for an interface to depend on a structured
type or a function type since neither type has a hidden implementation.

Here are a couple examples of simple type interfaces:

```go
// This interface defines the methods supported by all angular types.
type Angular interface {
	AsDegrees() float64
	AsRadians() float64
}

// This interface defines the methods supported by all complex types.
type Complex interface {
	GetReal() float64
	GetImaginary() float64
	GetMagnitude() float64
	GetPhase() Angular
}
```

Notice how the `Complex.GetPhase()` method returns a value of type `Angular`
which is also an interface.

Interfaces may be more complex as long as the set of methods they define is a
cohesive set of methods. The following example interfaces demonstrate this:

```go
// This interface defines the methods supported by all temporal elements.
type Temporal interface {
	// Return the entire time in specific units.
	AsMilliseconds() float64
	AsSeconds() float64
	AsMinutes() float64
	AsHours() float64
	AsDays() float64
	AsWeeks() float64
	AsMonths() float64
	AsYears() float64

	// Return a specific part of the entire time.
	GetMilliseconds() int
	GetSeconds() int
	GetMinutes() int
	GetHours() int
	GetDays() int
	GetWeeks() int
	GetMonths() int
	GetYears() int
}

// This interface defines the methods supported by all associative collections
// whose values consist of key-value pair associations.
type Associative[K any, V any] interface {
	GetKeys() []K
	GetValue(key K) V
	GetValues(keys []K) []V
	SetValue(key K, value V) V
	RemoveValue(key K) V
	RemoveValues(keys []K) []V
	RemoveAll()
	SortAssociations()
	SortAssociationsWithRanker(ranker RankingFunction)
	ReverseAssociations()
}
```

Again, each interface only depends on either Go native types or other
interfaces. A good rule–of–thumb for writing maintainable code is:

> Concrete types depend on abstract types, not the other way around.

The Go language helps enforce this rule by not allowing **circular** dependencies
between packages.

#### Abstract Types
A fun fact about the Go language is that in spite of the fact that Go has the
concept of an interface, under–the–covers Go really deals with formal—as in
mathematical—sets of method signatures. If two interfaces define the same set of
method signatures they are perceived as the same interface _even if the
**symantics** behind each interface are completely different_. It's true! Check
it out in the Go Playground [here](https://go.dev/play/p/9n_tAr2nY0i).

This is why Go does not provide an explicit way to tell the compiler that a
concrete type implements specific interfaces. The compiler won't tell you if you
forgot a method from one of the interfaces—or more likely, notice when a new
method signature has been added to an interface.

Fortunately, there is a nice way to structure your interfaces such that the
compiler **will** notice when a method is missing from a concrete type. As
stated in the [encapsulated types](#Encapsulated-Types) section, the constructor
for a concrete type should return an abstract type interface rather than a
pointer to the concrete structure type.

The abstract type consolidates all of the interfaces that must be supported by
concrete examples of that type. For example, a concrete `List` type must support
all of the interfaces defined in the abstract `ListLike` type. Here are some
good examples of the abstract types associated with specific collections found
in the
[https://github.com/craterdog/go-collection-framework](https://github.com/craterdog/go-collection-framework/wiki):

```go
// This interface consolidates all the interfaces supported by catalog-like
// collections.
type CatalogLike[K Key, V Value] interface {
	Sequential[Binding[K, V]]
	Associative[K, V]
	Sortable[Binding[K, V]]
}

// This interface consolidates all the interfaces supported by list-like
// collections.
type ListLike[V Value] interface {
	Sequential[V]
	Accessible[V]
	Updatable[V]
	Searchable[V]
	Malleable[V]
	Sortable[V]
}

// This interface consolidates all of the interfaces supported by queue-like
// collections.
type QueueLike[V Value] interface {
	Sequential[V]
	FIFO[V]
}

// This interface consolidates all the interfaces supported by set-like
// collections.
type SetLike[V Value] interface {
	Sequential[V]
	Accessible[V]
	Searchable[V]
	Flexible[V]
}

// This interface consolidates all the interfaces supported by stack-like
// collections.
type StackLike[V Value] interface {
	Sequential[V]
	LIFO[V]
}
```

Remember, each abstract type is a set of **interfaces**—not a set of methods.
Since the abstract type defines **all** the methods that must be supported by
a concrete type that implements it, the compiler **will** generate an error when
the constructor for the concrete type tries to return an incomplete abstract
type. A pretty useful technique! To see the complete set of abstract interfaces
and abstract types from the above example click
[here](https://github.com/craterdog/go-collection-framework/blob/main/v2/abstractions.go).

