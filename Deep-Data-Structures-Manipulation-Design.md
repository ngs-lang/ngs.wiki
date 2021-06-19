# Deep Data Structures Manipulation Design - WIP

As data-focused programming language, Next Generation Shell should have deep data structures manipulaton as part of the standard library.

NGS GitHub Issue #437: [Design Deep Data Structures Operations](https://github.com/ngs-lang/ngs/issues/437)

## Requirements

* Minimal syntax changes (if at all)
* Customizable for user-defined types
* Should work with flat data structures as well (`Arr`, `Hash`)
* Integrate well with existing facilities
	* `=~` and patterns - [Universal Patten Matching](UPM-Design)
* breadth-first / depth-first (really needed?)
* support transformation (map-like behavior)
* support filtering (filter-like behavior)
* provide context to `deep_...` functions callbacks (path, etc), not only current value
* support passing arbitrary values from the callback to other callbacks invocations
* support in-place modifications?


## Sample use cases

* Remove all `Hash`es that match `{'url': ...}` which are in an array which resides under `extension` key in any `Hash` in the data.
* Remove all empty arrays/hashes/strings (or strings containing only spaces) from a data structure


## Prior Art

In no particular order:

* [XPath](https://en.wikipedia.org/wiki/XPath)
* [FHIRPath](https://hl7.org/fhirpath/) - note that FHIRPath was created for validation and hence lacks semantics for modification of the data. "... needs for path navigation, selection and formulation of invariants ..."
* [GraphQL](https://graphql.org/) - not sure if it's a good match for arbitrary nested data such as FHIR
* [Neo4j - native graph database platform](https://neo4j.com/)
* https://github.com/tobega/tailspin-v0/blob/master/TailspinReference.md#projections-and-lenses (thanks u/tobega)
* Libraries
	* [Data::Walk](https://metacpan.org/pod/Data::Walk)
	* [deep](https://github.com/jeffomatic/deep)

## Design

* Basic traverse functions such as `deep_each()` (or `each_deep()` or maybe extend `each()` ?)
	* Handle gracefully mix of `Arr` and `Hash` (typical components of deep data structures) with regard to callback paramaters.

## Open Issues / To Think

* Base the solution exclusively on Universal Pattern Matching?
	* Probably not, sounds like `filter()`-like and `map()`-like functionality should be in anyway.
* A function to get to element at given path? Example: `data.at([0, "a", 10, "b"])`
	* How to behave for missing path? Exception?
	* Would it work with patterns for path and handle multiple paths? (Example: `data.at([Int, {"x": 1}])`)
* Visit the node first or children first?
	* Implement as `visit_node()` and `visit_children()`?
	* `visit_node()` would be a no-op for non-tree containers such as `Arr`?
* "view" design that would allow modifying or operating on previously selected paths/items.
* Context object (to pass to callbacks to each/visit/etc) with
	* Current path
	* Most recent container, index/key, and value
* Should callbacks be multimethods? (Considering that currently there is no syntax for expressing unnamed multimethods so specifying multimethod inline is not straightforward).
* Naming: `deep_...` vs `..._deep`

## Information

* Searches:
	* `nested data structures`
	* `deep data structures`
	* `graph data structures` (less applicable)

## Minimalistic Start - Code from a Project

```
F walk(x, cb:Fun) {
	cb(x)
}
F walk(a:Arr, cb:Fun) {
	cb(a)
	a.each(walk(X, cb))
}
F walk(h:Hash, cb:Fun) {
	cb(h)
	h.eachv(walk(X, cb))
}
```
