# NGS interactive UI

## Requirements

* All operations made via a UI, including mouse operations in GUI _must_ have and display textual representation, allowing: copy / paste / save to a file / send to friend / log in history
* Ability to support several i/o modules
	* Console module
		* `LayoutManager` to handle widgets layout on the screen (the counterpart of web layout engine in the browser)
			* Dynamic width support for Table and probably other objects on the screen
		* Use last line for status() as in apt/apt-pkg/install-progress.cc
	* Later: web module
* Commands prompt and input area at the bottom
* Commands / Processes handling
	* Each process will have its own area on the screen
	* Truncated stdout/stderr: Commands' outputs displayed below the commands up to max N lines then scroll the output in a small window below the command. When there is more output than a human can process - don't display it and suggest saving it to a file (maybe).
	* Option to view full stdout/stderr in a pager
	* Not to block, allow typing next commands even if previous command(s) still run(s)
	* Provide good feedback. In GUI for example, this can be green / red icon near a completed command to show exit status. Tweaking prompt to include such info or typing `echo $?` all the time is not what I dream about.
	* Commands scroll up, new commands are added at the bottom. When a command that haven't completed yet, reaches top of the screen, it can be converted to a mini-area at the top (right?) of the screen, representing the command and current progress (and exit status later).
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
* Display structured results as such (JSON, Yaml, ...)
	* Most of the data dealt with is tables. List of files, list of instances in a cloud, list of load balancers. Amazing that none of current UNIX shell tools (I heard of) don't treat the data as such. The closest you get is set of records in `awk`. Well, if the fields in records are the same it's actually a table. `$1` in awk could be `id` or `name`, referencing the data by column name and not by field number. Yes, you have `jq` and it's close but it still works (in best case) with list of records with same fields. PowerShell has something in that direction (`Get-Process | Where-Object {$_.handles -gt 200}`)[https://technet.microsoft.com/en-us/library/ee177028.aspx] + `Format-Table`.
	* (Maybe) Allow editing it and saving to file.
	* (Maybe) Allow write jq filters in (G)UI by selecting the elements	
* Commands history: among duplicate commands all but last should be grayed out, so that non-grayed out commands are unique.
* When hover over an object, highlight the same object everywhere it appears on the screen.
* [later] Confirmation mode. One user in collaboration mode gives the command to execute, another user must approve the command for execution.
* [later] Underline red/green for existing/non-existing files? Fish shell does it for the commands.

## Open issues

* How to deal with a command that requires interaction.

## Ideas

### Confined output of a program

External programs' outputs will be confined. The main readme contains many ideas about this (which should be move from readme to this page).

* Ideas contributed by @deckar01 - https://github.com/ngs-lang/ngs/issues/19
