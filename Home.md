* let and var

* types
  - Bool
  - Int
  - Double
  - String
  - Optional
  - Array

```swift
let numbers = [1, 10, -5, 700]
```

* control flow
  - for loop
  - while loop
  - if, else, else if
  - switch..case
  - optional binding
  - break


```swift
if let x = Int("XVIII") {
  // do something
} else {
  // do something else
}
```

```swift
var x = 0
while x < 100 {
   x += 10
}
```

Explain the difference between these two chunks of code:

```swift
if x <= 0 {
  // do something
} else {
  // do something else
}
```

```swift
if x <= 0 {
  // do something
}

if x >= 0 {
  // do something else
}
```

* Parts of a function
  - name
  - parameter list
  - return type
  - body

```swift
func doSomething(x: Int, y: Int) -> Bool {

   var result = true

   // some code goes here

   return result
}
```

## User-defined data types

* enum
  - rawValue
* struct

```swift
enum Directions {
   case north, south, east, west
}

enum Planets : Int {
  case mercury = 1
  case venus = 2
}

print(Planets.venus.rawValue)

let d = Directions.north

switch d {
  case Directions.south: print("South")
  case Directions.north: print("Going north")
  default:               print("I don't care about east and west")
}
```

```swift
struct Person : CustomStringConvertible {
  let first : String
  let last : String

  var description : String {
     return "\(first), \(last)"
  }
}

let prof = Person(first: "Lane", last: "Schwartz")
```

## Input and output

* readLine()
* print()
* string interpolation `let s = "The answer is \(6 * 9)"`
* CommandLine.arguments
* CustomStringConvertible
* initializers
* difference between a member variable (properties) and other variables