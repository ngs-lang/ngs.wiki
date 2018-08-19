# NGS interactive UI

## Requirements

* Ability to support several i/o modules
	* Console module
		* `LayoutManager` to handle widgets layout on the screen (the counterpart of web layout engine in the browser)
			* Dynamic width support for Table and probably other objects on the screen
	* Later: web module
* Commands prompt and input area at the bottom (all modules)
* Processes have their own area on the screen (all modules)
	+ Truncated stdout/stderr
	+ Option to view full stdout/stderr in a pager

## Ideas

### Confined output of a program

External programs' outputs will be confined. The main readme contains many ideas about this (which should be move from readme to this page).

* Ideas contributed by @deckar01 - https://github.com/ngs-lang/ngs/issues/19
