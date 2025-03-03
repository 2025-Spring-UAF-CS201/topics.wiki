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

## Sample D-3

```swift
let label = "The width is"

// 1) What is the type of label?
//    String

let width = 94

// 2) What is the type of width?
//    Int

let widthLabel = label + width

// 3) The code above doesn't compile.
//   a) Explain why
//      The code is trying to use + on a String and an Int.
//      Swift won't automatically convert an Int to a String
//
//   b) Fix the error
//      Explicitly convert width to a String
//
// let widthLabel = label + String(width)
```

## Sample D-4

```swift
// Create a variable of type Int
//
// Use String interpolation 
//   to print a message that includes 
//   that integer value

let apples = 3

print("I have \(apples) apples")

// This will print:
// I have 3 apples
```

## Sample D-5

```swift
// 1) Write a function 
//    called isOdd 
//    that takes an Int as a parameter
//    and returns a Boolean
//    (true if odd, otherwise even)

func isOdd(number: Int) -> Bool {

    if number % 2 != 0 {
        return true
    } else {
        return false
    }
    
}

// 2) Call the function
//
if isOdd(number: 7) {
    print("7 is odd")
}

// 3) What are the four parts of every function?
//    Identify these four parts in the function above
//
// - function name: isOdd
// - function parameters: (number: Int)
// - function return type: Bool
// - function body: everything between {}
```


# Part A

## Sample question

```swift
func printForwards(numbers: [Int]) {

    for number in numbers {
        print(number)
    }

}

// Implement the following function
//
// Print each item starting with the last one
//
// You may only use:
// - a for loop with a range
// - subtraction
// - numbers.count
// - square brackets to access an array element
// - print()
//
func printBackwards(numbers: [Int]) {

    let lastIndex = numbers.count - 1

    for i in 0...lastIndex {

        print(numbers[ lastIndex - i ])

    }

}

printBackwards(numbers: [10, 9, 8, 7])
```