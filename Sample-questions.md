# Part D

## Sample D-0

```swift
// Write hello world in Swift
print("Hello, world")

// How do I run this file at the terminal?
//
// swift d0.swift

// How do I compile this file into an executable?
//
// swiftc d0.swift   -->   d0

// How do I run the compiled executable?
//
// ./d0
```

## Sample D-1

```swift
// Write a simple program
//
// In the program, you should 
//  - create a variable with an initial value
//  - then change the value
//  - then print the changed value

var greeting = "Hello"

print(greeting) // Will print Hello

greeting = "Greetings, Earthling"

print(greeting) // Will print new greeting
```

## Sample D-2

```swift
//
// 
//  The following code does not compile.
//
// 1) Explain clearly why
// 2) Fix the code

let x = 17
x += 3
print(x)

// 1) Why?
//
// x is declared using let, 
//   which makes it a constant that can't be changed
//
// 2) Fix
//
// Change let x to var x
```