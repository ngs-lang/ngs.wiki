# NGS Input/Output Design - WIP

## Requirements (WIP)

* `echo()`, `log()`, `warn()`, `debug()`, etc functions should continue working as is (without any changes to code)
  * It is OK to change the implementation and have some underlying complexity to allow the required flexibility
* Support being the backend of Web UI
* Support being the backend (aka kernel) of [Jupyter](https://jupyter.org/)
* Very convenient work with
  * stdin/stdout/stderr
  * files
* Support blocking IO (at least as interface) because it's very convenient in many cases
* Support messages routing considering the following use case: in console, some messages will go to stdout and some to stderr while when functioning as a Jupyter or Web backend the messages will go through same channel/socket.
* Each message should carry rich metadata which can be lost during serialization, when the destination does not support the provided metadata.

## Design

* Global `IO` variable, instance of (what?), encapsulating both input and output.

## TODO

## Maybe Steal Ideas from

* [Netty Channels](https://netty.io/4.1/api/io/netty/channel/package-summary.html)
* [Java Streams](https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html)
* [ReactiveX](https://github.com/ReactiveX)
* [Reactive Streams](https://www.reactive-streams.org/)
* [Go Channels](https://golang.org/doc/effective_go#channels)

## Open Issues / Maybe TODO

* Have a `Buf` type?
