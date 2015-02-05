# Contents
* [[Unwrapping|https://github.com/ccphan/wikiit/wiki/Misc-Swift-&-Development-Notes#unwrapping]]

# Optionals
New concept in Swift.  Allows you to indicate the _absence_ of a value for _any type_.  This _valueless_ state is indicated by special value __nil__.

### Defining an Optional variable
```
var optionalVariable: Int?
# optionalVariable created and contains no value (indicated by nil)

optionalVariable = 1
# optionalVariable now contains optional value1
```

### Unwrapping
If you were to inspect an optionalVariable you would notice that the value is not 1 but an optional value `{Some 1}`.  You can access the underlying value by appending __!__ (exclamation mark) to the optional variable.
```    
optionalVariable!
```

However unwrapping an optional variable with _nil_ will result in a compile error.  You would there need to check for _nil_ and if certain that the variable does contain a value, then unwrap it.  Something like:
```
if optionalVariable != nil {
  let unwrappedVariable = optionalVariable!
  // do something with unwrappedVariable
}
```
### Optional Binding
“You use optional binding to find out whether an optional contains a value, and if so, to make that value available as a temporary constant or variable. Optional binding can be used with if and while statements to check for a value inside an optional, and to extract that value into a constant or variable, as part of a single action.”

Excerpt From: Apple Inc. “The Swift Programming Language.” iBooks. https://itunes.apple.com/us/book/swift-programming-language/id881256329?mt=11

So the previous code can be more succinctly done as:
```
if let unwrappedVariable = optionalVariable {
  // do something with unwrappedVariable
}
``` 

# Closures
Functions are actually a special case of closures: blocks of code that can be called later. The code in a closure has access to things like variables and functions that were available in the scope where the closure was created, even if the closure is in a different scope when it is executed—you saw an example of this already with nested functions. You can write a closure without a name by surrounding code with braces ({}). Use in to separate the arguments and return type from the body.

```
var numbers = [20, 19, 7, 12]

numbers.map({
    (number: Int) -> Int in
    let result = 3 * number
    return result
})
```

You have several options for writing closures more concisely. When a closure’s type is already known, such as the callback for a delegate, you can omit the type of its parameters, its return type, or both. Single statement closures implicitly return the value of their only statement.

```
let mappedNumbers = numbers.map({ number in 3 * number })
mappedNumbers
```

And if the last parameter to a method is a closure, it can be written outside the parenthesis, as a trailing closure.

```
let mappedNumbersV2 = numbers.map() { number in 3 * number }
mappedNumbersV2
```

# Tuples

```
func jediGreet(name: String, ability: String) -> (farewell: String, mayTheForceBeWithYou: String) {
    return ("Good bye, \(name).", " May the \(ability) be with you.")
}

let retValue = jediGreet("old friend", "Force")
println(retValue)
# " (Good bye, old friend.,  May the Force be with you.) "

println(retValue.farewell)
# " Good bye, old friend. "

println(retValue.mayTheForceBeWithYou)
# " May the Force be with you."

let padawans = ["Knox", "Avitla", "Mennaus"]
padawans.map({
    (padawan: String) -> String in
    "\(padawan) has been trained!"
})

# ["Knox has been trained!", "Avitla has been trained!", "Mennaus has been trained!"]

```

# NSString

```
var newString = "HelloWorld"
var newTypeString = NSString(string: newString)

newTypeString.substringFromIndex(2)                                 # "lloWorld"
newTypeString.substringToIndex(2)                                   # "He"
newTypeString.substringWithRange(NSRange(location: 2, length: 5))   # "lloWo"
newTypeString.containsString("Hello")                               # true
newTypeString.componentsSeparatedByString("W")                      # ["Hello", "orld"]
newTypeString.uppercaseString                                       # "HELLOWORLD"
newTypeString.lowercaseString                                       # helloworld
```

# Structures and Class
Structures and Class are similar except for 2 main differences:
1. Classes have can inheritance and Structures can not.
2. Structures are passed by _value_ and classes by _reference_.

# Implicit _let_ on function parameters

i.e. arguments are _read only_
```
func somefunction (arg1: [String], arg2: Double) { ... }
```
Can be thought as:
```
func somefunction (let arg1: [String], let arg2: Double) { ... }
```

# Enum and the Printable protocol

Say you had the following structures defined:
```
private enum Op { 
    case Operand(Double)  // associate a double with enumerated case
    case UniaryOperation(String, Double -> Double)  // associate function with this case
    case BinaryOperation(String, (Double, Double) -> Double)
}

private var optStack = [Op]()
```

And you wanted to debug this via print statements to see the contents of the Op values in the stack.  What you would find is that Swift will try to convert the enum Op members to strings but the best it would do we be [(Enum Value)]

```
println("\(optStack)")

# [(Enum Value), (Enum Value), (Enum Value), ... ]
```

What you'll need to do is have the enum conform to the `Printable` protocol and within the enum implement the computed `description` property.

```
 private enum Op: Printable {  // implement Printable protocol which is just the computed property description
    case Operand(Double)  // associate a double with enumerated case
    case UniaryOperation(String, Double -> Double)  // associate function with this case
    case BinaryOperation(String, (Double, Double) -> Double)
   
    // convert enum members into strings - for debugging
    var description: String {
        get {
            switch self {
            case .Operand(let operand):
                return "\(operand)"
            case .UniaryOperation(let symbol, _):
                return symbol
            case .BinaryOperation(let symbol, _):
                return symbol
            }
        }
    }
    }
```


# NSTimer 

Creates and returns a new NSTimer object and schedules it on the current run loop in the default mode.
```
var timer = NSTimer.scheduledTimerWithTimeInterval(<#ti: NSTimeInterval#>, target: <#AnyObject#>, selector: <#Selector#>, userInfo: <#AnyObject?#>, repeats: <#Bool#>)
```
[See documentation] (https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSTimer_Class/#//apple_ref/occ/clm/NSTimer/scheduledTimerWithTimeInterval:target:selector:userInfo:repeats:)

### Formatting NSTimer
```
// returns in format Jan 29, 2015, 12:00PM
creationDate = NSDateFormatter.localizedStringFromDate(NSDate(), dateStyle: .MediumStyle, timeStyle: .ShortStyle)
```

# Protocols, Delegates and TableViews

### Protocols
List of methods that specifies a 'contract' or 'interface'.

Eg. Protocol declares a single method `Speak`
```
protocol Speaker {
  func Speak()
}
```

Any class that _conforms_ to this _Speaker_ protocol must implement `Speak` method.
```
class Bob: Speaker {
  func Speak() {
    println("Hello, I'm Bob")
  }
}
```

### Optional Protocols
Specify the `@objc` and `optional` keywords.
```
@objc protocol Speaker {
  func Speak()
  optional func TellJoke()
}
```

### Delegates
Is simply a _variable_ that conforms to a protocol.

Keeping with the Speaker protocol example:
```
class DateSimulator {
 
  let a:Speaker
 
  init(a:Speaker) {
    self.a = a
  }
 
  func simulate() {
    println("Off to dinner...")
    a.Speak()
  }
}
 
let sim = DateSimulator(a:Bob())
sim.simulate()
```