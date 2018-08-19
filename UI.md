# NGS interactive UI

## Requirements

* Ability to support several i/o modules
	* Console module
		* `LayoutManager` to handle widgets layout on the screen (the counterpart of web layout engine in the browser)
			* Dynamic width support for Table and probably other objects on the screen
		* Use last line for status() as in apt/apt-pkg/install-progress.cc
	* Later: web module
* Commands prompt and input area at the bottom (all modules)
* Processes have their own area on the screen (all modules)
	+ Truncated stdout/stderr
	+ Option to view full stdout/stderr in a pager
* Interactivity
	* Keep in mind that many of the widgets will be interactive, not just a static text dump
	* Interactive data types
		* Protocol for specifying operations on the interactive data types
		* Should gracefully degrade when go to file or piped to another program instead of interactive UI
	* Allow navigation on the screen, choosing operations from a menu for the objects
	* History of operations in context menu - all actions must have textual representation. This enables history.
	* Interoperability with non-NGS scripts. External programs should be able:
		* Detect running under NGS
		* Return interactive objects

## Ideas

### Confined output of a program

External programs' outputs will be confined. The main readme contains many ideas about this (which should be move from readme to this page).

* Ideas contributed by @deckar01 - https://github.com/ngs-lang/ngs/issues/19
