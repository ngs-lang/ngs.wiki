# NGS Serialization Design (WIP)

## Requirements

* Forward and backward compatibility
* Easily processable (as much as practical) by existing text processing tools

## Design

* For compatibility with external tools
	* Line-based format
	* JSON will be used
	* JSON parts will be easily extractable
	* JSON parts will convey information that is of interest to external tools: the main data.
	* Easily extractable JSON parts will not convey information that is of interest mostly no NGS, such as types and view options.
* For forward and backward compatibility
	* Each metadata item (key-value pair) will be classified into one of the following categories, specifying behaviour of an unserializer that doesn't know how to handle the item.
		* "error" - unserializer must know how to process the given item, otherwise it's an error.
		* "keep" - keep the item for further processing down the line
		* "remove" - remove the item

## Open Issues / Unfinished thoughts

* Consider a place for external tools to place their data which will be ignored by and preserved by NGS
* JSON-based? This would allow more interoperability.
* Support several serialization formats? In this case one of them could be `awk` compatible.
* Cryptographically sign locally generated serialized data so it could be more "trusted"?
	* If yes, JWT is probably the best signature format
	* Allow several signatures? Should allow easy certificates rotation, etc.
* Network friendliness (frames)
* One-to-one mapping to JSON? to YAML? Maybe something like `{"meta": ..., "data": [...]}`
* `awk` processable?
* It would be nice to have `echo(Table)` for non-TTY be in exactly the same format as the rest of the serialization.

## Scratchpad

( Place for thoughts and experiments )

Take 1:

	# The first line must fit into 256 bytes
	"NGS-SERIALIZED" <VERSION as base10 integer> <LENGTH-IN-BYTES as base10 integer>
	"META" <JSON>
	"VIEW" <JSON>
	# The following line may repeat?
	"DATA" <JSON>

	NGS-SERIALIZED 1 nnn
	META {"type": "ngs:type:Table2"}
	VIEW {"columns": ["VpcId", "Tags"]}
	DATA {"VpcId": "vpc-xxx", "Tags": {...}}
	DATA {"VpcId": "vpc-yyy", "Tags": {...}}

* Prefixing each line with a keyword is probably not a good idea because it won't be easily processable in bash with `... | while read json;do ...;done`
* The number of bytes is not easily updateable by external (text processing) tools.

Take 2:

	# NGS-SERIALIZED {"version": 1}
	# META {"type": "ngs:type:Table2"}
	# VIEW {"columns": ["VpcId", "Tags"]}
	{"VpcId": "vpc-xxx", "Tags": {...}}
	{"VpcId": "vpc-yyy", "Tags": {...}}

* It will be easier for everyone if the format could be processed by `...| sed 1,2d`.

Take 3:

	NGS-SERIALIZED
	{"version": 1, "description": "human-readable description", "meta": {"type": "ngs:type:Table2"}, "view": {"columns": ["VpcId", "Tags"]}}
	{"VpcId": "vpc-xxx", "Tags": {...}}
	{"VpcId": "vpc-yyy", "Tags": {...}}

* Need to add signatures

Take 4:

	NGS-SERIALIZED
	{"version": 1, "description": "human-readable description", "meta": {"type": "ngs:type:Table2"}, "view": {"columns": ["VpcId", "Tags"]}}
	{"VpcId": "vpc-xxx", "Tags": {...}}
	{"VpcId": "vpc-yyy", "Tags": {...}}
	# SIGNATURE <JWT>
