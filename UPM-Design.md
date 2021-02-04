# UPM Language Feature Design

Universal Pattern Matching is an attempt of generalization of different pattern matching facilities in NGS and other programming languages.

## Reasoning

Many programming languages have pattern matcing facilities. They are presented as separate language facilities. It might be benefecial to look at all these facilities and use cases in a more generic way, allowing simpler and consistent mental model.

This work is a mental exploration (currently mostly a brain dump) of the idea.

## Requirements

* Simple and consistent mental model
* Fit well into NGS
	* Fit into overall language design
	* Minimal amount of new syntax
	* Integration with the `test` facility
	* Integration with `assert` method
	* Maximal similarity to how the data would be constructed
	* Consider error messages for patten matching failure to be attributes of the predicate.
* Support multiple data structures
	* Scalars
	* Eachable1 and Arr containers (Array, List, etc in other languages)
	* Hash and Namespace containers (Associative arrays, Dictionaries, etc in other languages)
* Explore possiblity of bidirectional use (like deserialize and serialize / unpack and pack):
	* Direction one: data + pattern -> interesting data
	* Direction two: interesting data + pattern -> data
* Unconditional execution of code whenever particular sub-pattern matches
* Execution of code as matching predicates
	* Consier special casing a function of one parameter and expected result. This way automatic reporting (of failure) will be easier: "The `len` of sub-pattern blah expected to be `2`".
* In cases where the result is needed (resulting data structure in cases similar to PEG parsers), support multiple strategies for aggregating/building the results:
	* Bool
	* Arr
	* Hash
	* (etc)
* A way to disable backtracking after particular sub-pattern matches
* Capturing and assignment to variables
* Convenient way to express current object pattern as well as dive into the object. Example: expressing that current object is expected to be of type `MyType` *and* have the field `field1` matching pattern `pat1`.
* Back references
	* The "regular" way, to be able to use matched data as part of another pattern
	* Think parsing WAV or other [TLV](https://en.wikipedia.org/wiki/Type-length-value) encoded data
* Operate on streams (maybe with limited functionality to prevent unlimited memory consumption)
* Convenient way to provide custom parsing errors messages
* Consider easy expression of pattern / action and patern / value pairs.
	* Pattern / action - `awk` like
	* Pattern / value - for result aggregation/building
* Default values for results/variables corresponding to unmatched (sub-)patterns
* Try to unify `if`, `cond`, `match`, `while`
* References to orignal data (position in a string, container+key, etc) so it could potentially be modifed or new data can be constructed where the matched parts are replaced with somthing else.
* Ability to include sub-patterns (somewhat similar to referencing other rules in PEG)
* A way to exclude from capturing (for some sub-patterns such as whitespace)

## Nice to Haves

* Ability to express a delimiter (when a sub-pattern repeats)


## Prior Art

Pattern matching concept is well-established (TODO: continue here)

Following is a non-comprehensive list of facilities to be considered for generalization, forming the Universal Pattern Matching facility.

In no particular order:

* [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression)
* [Multiple Dispatch](https://en.wikipedia.org/wiki/Multiple_dispatch)
* [Perl Grammars](https://docs.raku.org/language/grammars)
* [PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar)
* [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
* [Expect](https://en.wikipedia.org/wiki/Expect)
* [AWK](https://en.wikipedia.org/wiki/AWK)
* [pack](https://perldoc.perl.org/functions/pack) and [unpack](https://perldoc.perl.org/functions/unpack) from Perl
* `scanf()` from C


## NGS Facilites

Following is the list of facilities to be considered for generalization, forming the Universal Pattern Matching facility.

Followig NGS methods and facilities could be expressed as pattern matching (in some abstract, not very well thought through notation).

* `any(container, pattern)` -> `container` matches: `start repeat(anything) pattern repeat(anything) end`
* `all(container, pattern)` -> `container` matches: `start repeat(pattern) end`
* `each(container, callback)` -> `container` matches: `start repeat(always_succeed(run(callback))) end`
* `take(container, pattern)` (also known as `take_while()` in other languages) -> `start capture(repeat(pattern)) repeat(anything) end`
* `drop(container, pattern)` (also known as `drop_while()` in other languages) -> `start repeat(pattern) capture(repeat(anything)) end`
* `if a == 1 then` - the `a == 1` can be seen as a degenerated case of pattern matching (scalar data vs constant pattern)
* `filter(container, pattern)` -> `container` matches: `start repeat(always_succeed(pattern then_run collect)) end`
* `reject(container, pattern)` -> `container` matches: `start repeat(always_succeed(not(pattern) then_run collect)) end`
* `map(container, mapper)` -> `container` matches: `start repeat(always_succeed(collect(run(mapper)))) end`.
* `my_array[pred1..pred2]` -> `my_array` matches: `start repeat_nongreedy(Any) pred1 capture(repeat_nongreedy(Any)) pred2 repeat(Any) end`

## Open Issues

* Whole match or partial match by default?
* Success and failure return values (currenlty, `MatchSuccess` and `MatchFailure`). This might need to change for PEG-like parser use case.
