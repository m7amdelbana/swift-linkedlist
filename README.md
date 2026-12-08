# Swift Linked List

A generic singly linked list in Swift, written as a playground so you can run and change it step by step.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![Xcode](https://img.shields.io/badge/Xcode-Playground-147EFB)

## Operations

| Method | Description | Complexity |
| --- | --- | --- |
| `push(_:)` | Adds a value at the front | O(1) |
| `append(_:)` | Adds a value at the end | O(1) |
| `insert(_:after:)` | Adds a value after a given node | O(1) |
| `node(at:)` | Finds the node at an index | O(n) |

## Example

```swift
var list = LinkedList<Int>()
list.push(3)
list.push(2)
list.push(1)
print(list) // 1 -> 2 -> 3

let middle = list.node(at: 1)!
list.insert(-1, after: middle)
print(list) // 1 -> 2 -> -1 -> 3
```

## Run it

```bash
git clone https://github.com/m7amdelbana/swift-linkedlist.git
cd swift-linkedlist
open "exp1-linkedlist.playground"
```

Run the playground and read the output in the console.

## Good to know

Unlike arrays, linked lists do not keep their elements next to each other in memory. Adding at either end is fast, but reaching an element by index means walking the list.

`LinkedList` is a struct built on reference-type nodes, so copies share the same nodes. Adding copy-on-write is a good next exercise.

> Written in 2019 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
