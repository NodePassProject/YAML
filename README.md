# YAML

A pure-Swift YAML 1.1/1.2 parser that turns a document into a tree of `Node` values, used by
[Anywhere](https://github.com/NodePassProject/Anywhere) to read Clash configurations.
No dependencies.

## Usage

```swift
import YAML

let root = try Node(yaml: text)

for proxy in root["proxies"]?.sequence ?? [] {
    let name = proxy["name"]?.string
    let port = proxy["port"]?.string.flatMap(Int.init)
}
```

## Node

```swift
public enum Node: Hashable, Sendable {
    case null
    case scalar(String)
    case sequence([Node])
    case mapping([Pair])
}
```

- Scalars stay strings; numbers and booleans are converted by the caller.
- Plain `~`, `null`, `Null`, `NULL`, empty values and `!!null`-tagged scalars become `.null`.
- Mappings keep their keys in document order as `[Node.Pair]`. `node["key"]` returns the value of the
  first pair whose key is that string.
- `isNull`, `string`, `sequence` and `mapping` read a node without a `switch`.

## Supported syntax

Block and flow collections; plain, single-quoted, double-quoted, literal (`|`) and folded (`>`)
scalars; anchors and aliases; tags; `%YAML` and `%TAG` directives; comments.

- Only the first document of a stream is returned.
- Aliases are resolved to a copy of the anchored node. Merge keys (`<<`) are not expanded and stay
  ordinary keys.
- Tags other than `!!null` are accepted and ignored.
- Collections nested deeper than 128 levels, counting nodes reached through aliases, are rejected.

## Errors

`Node(yaml:)` throws `YAMLError`, with the `problem`, its one-based `location` (line and column)
and, where available, the `context` it occurred in:

```
did not find expected key at line 3, column 2, while parsing a block mapping at line 1, column 1
```

## Requirements

iOS 18, macOS 15, tvOS 18 or watchOS 11; Swift tools 6.4.
