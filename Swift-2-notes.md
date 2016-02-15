Notes from Swift: [Programming, Master's Handbook](http://amzn.com/B010QCYBIS).

## Atomic Data Types

1. Booleans: `True` or `False`
1. Integers: Positive and negative whole numbers
1. Characters: Single ASCII symbol or letter
1. Floats: Decimal numbers.

## Data Sequences & Combinations

1. Strings: Characters in sequence
1. Lists: **Mutable** sequence of individual elements: `[3, 1, 4, 9, 2]`, `["Apple", "Banana", "Caramel"]`, `[true, false, true, true]` (values are typically of the same data type)
1. Enumerations: **Immutable** sets of data values (values are the same data type)
1. Itemizations: Combination of different data types to form a finite set: `[false, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, true]`

## Comments

```swift
// <- this is a single-line comment
/*
 * <- this is a multi-line comment
 */
```

## Atomic Data

* Booleans must be lowercase `true, false`
* Floats need to have `0` and a decimal place: `0.12` (not `.12`)

## Data Definitions

* `let` declares an **immutable** constant
* `var` declares a **mutable** variable
* Commas not required at end of lines

## Compound/Composite Data

### Class and Struct Variables in Swift

… are made up of atomic data and/or other composite structures.

These can be classes or structs.

> Think of Classes as Blueprints for a house, and Objects as actual houses designed from the Blueprints.

* Classes = more flexible
* Structs = Quicker to load and access

> The rule of thumb is: if you want something quick and simple, design a Struct. If you want flexibility, design a Class.

```swift
// Class:
class fooClass {
	let baz = 1
}
let test1:fooClass = fooClass()
print(test1.baz) // 1
// Struct:
struct fooStruct {
	let baz = 2
}
let test2 = fooStruct()
print(test2.baz) // 2
```

## Optional Variables using `?`

… are variables that can be defined but do not require an initial value:

```swift
let fark:String?
// ... later:
fark = "hello"
```

## Optional Variables using `!`

> In a type declaration the ! is similar to the ?. Both are an optional, but the ! is an “[implicitly unwrapped](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/TheBasics.html#//apple_ref/doc/uid/TP40014097-CH5-ID334)” optional, meaning that you do not have to unwrap it to access the value (but it can still be nil).  
– http://stackoverflow.com/a/24122706/922323

## Functions

Overall, the syntax structure for Swift functions are so:

```swift
func functionName(<inputName>:<input DataType>)-><output DataType> {
	
	// Your function’s actions here …
	
	return data // Must match output DataType.
	
}
```

If your Swift function has no data outputs, simply set its output type to `Void`.

## Generic function

Use `<xxx>` to declare the generic object type being passed in:

```swift
func typeof<obj>(obj:obj)->String {
	return Mirror(reflecting:obj).description
}
```

You could even pass back the same generic object in the `->obj` return value.