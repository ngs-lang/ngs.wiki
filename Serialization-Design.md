# NGS Serialization Design (WIP)

## Requirements

* Forward and backward compatibility

## Design

## Open Issues / Unfinished thoughts

* JSON-based? This would allow more interoperability.
* Support several serialization formats? In this case one of them could be `awk` compatible.
* Cryptographically sign locally generated serialized data so it could be more "trusted"?
* Network friendliness (frames)
* One-to-one mapping to JSON? to YAML?
* `awk` processable?

## Scratchpad

	# The first line must fit into 256 bytes
	"NGS-SERIALIZED" <VERSION as base10 integer> <LENGTH-IN-BYTES as base10 integer>
	"META" <JSON>
	"VIEW" <JSON>
	# The following line may repeat?
	"DATA" <JSON>
