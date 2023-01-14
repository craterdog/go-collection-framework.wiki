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

### Release v1.9.1 (January 14, 2023)
 * Deprecated the `Indexed.GoIndex()` method since it is a lower level method.
 * Fixed issue #10: [The collator does not handle tilda types correctly.](https://github.com/craterdog/go-collection-framework/issues/10)
 * Fixed issue #12: [The Array type calls the default CompareValues() function even when the List type overrides it with its own function.](https://github.com/craterdog/go-collection-framework/issues/12)

### Release v1.8.0 (December 15, 2022)
 * Added a `CatalogFromArray(array)` constructor to be consistent with the other collection types.
 * Added unit test cases for all (testable) `panic` statements in this package.

### Release v1.7.0 (November 14, 2022)
 * This is the first supported release of this project.

