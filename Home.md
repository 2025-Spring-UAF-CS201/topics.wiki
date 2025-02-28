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
  - optional binding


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
