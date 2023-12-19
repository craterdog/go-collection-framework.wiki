<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Summary
This page lists all supported releases of the _Go Collection Framework_ project.
The version numbers have the usual meaning in the industry:
 * v1.x.x - represents a _major_ release with changes to interfaces that are not
 necessarily backward compatible with previous releases.
 * v1.2.x - represents a _minor_ release with new features and bug fixes that
 should in general be backward compatible with previous releases.
 * v1.2.3 - represents an _emergency bug fix_ that could not wait for the next
 minor release.

In general, only the last two major releases and the last three minor releases 
for each supported major release will be supported. To submit a bug or
enhancement request for a supported release click
[here](https://github.com/craterdog/go-collection-framework/issues).

### Release v3.0.1 (December 18, 2023)
 * Fixed spelling error in the regular expression for matching collection
   contexts in the scanner.go file.
 * Changed parser.go file to return native Go arrays and maps for collections
   marked with contexts of "array" or "map" (lowercase rather than uppercase).
 * Added tests to the test directory that make sure the round trip parsing and
   formatting of native Go arrays and maps works correctly.
 * Reordered the methods in the Ratcheted interface to be in alphabetical order.
 * Changed the "array" argument to "values" in the `SortingFunction` and
   `Systematic` interface.
 * Changed the "sequence" argument to either "values" or "associations" as
   appropriate in the `FromSequence` constructors.

### Release v3.0.0 (December 17, 2023)
 * This is a new major version release that addresses some of the weaknesses
   of `v2`.  For the full list of changes included in this release click
   [here](https://github.com/craterdog/go-collection-framework/blob/main/v3/CHANGES.md).

### Release v2.2.0 (August 28, 2023)
 * Changed tabs to 4 spaces in all output for consistency.
 * Added a utility that can read in the formatted output for a collection to
 assist with loading and storing configurations.

### Release v2.1.0 (March 14, 2023)
 * The v1 code has been removed and will no longer be supported. This version of
 the v2 code is the latest and will be used as the starting point going forward.

### Release v2.0.1 (January 16, 2023)
 * Implemented enhancement request #20:
 [Remove Searchable interface support for Array type and decouple List type from Array type.](https://github.com/craterdog/go-collection-framework/issues/20)
 * Implemented enhancement request #22:
 [Remove AddAssociation() and AddAssociations() methods from the Associative[K, V] interface.](https://github.com/craterdog/go-collection-framework/issues/22)
 * Implemented enhancement request #24:
 [Remove the AddValues() methods from the LIFO and FIFO interfaces.](https://github.com/craterdog/go-collection-framework/issues/24)
 * Fixed bug #26:
 [v1 and v2: The collator isn't checking for nil values for interfaces, pointers, maps, arrays and slices.](https://github.com/craterdog/go-collection-framework/issues/26)

### Release v1.10.1 (January 16, 2023)
 * Implemented enhancement request #15:
 [Add support for Go struct types in the collator functions.](https://github.com/craterdog/go-collection-framework/issues/15)
 * Fixed bug #26:
 [v1 and v2: The collator isn't checking for nil values for interfaces, pointers, maps, arrays and slices.](https://github.com/craterdog/go-collection-framework/issues/26)

### Release v1.9.1 (January 14, 2023)
 * Deprecated the `Indexed.GoIndex()` method since it is a lower level method.
 * Fixed issue #10: [The collator does not handle tilda types correctly.](https://github.com/craterdog/go-collection-framework/issues/10)
 * Fixed issue #12: [The Array type calls the default CompareValues() function even when the List type overrides it with its own function.](https://github.com/craterdog/go-collection-framework/issues/12)

### Release v1.8.0 (December 15, 2022)
 * Added a `CatalogFromArray(array)` constructor to be consistent with the other collection types.
 * Added unit test cases for all (testable) `panic` statements in this package.

### Release v1.7.0 (November 14, 2022)
 * This is the first supported release of this project.

