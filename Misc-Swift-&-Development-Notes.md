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

### TableViews
Table views have a property called delegate – you can set it to a class that conforms to `UITableViewDelegate`. 
This is a protocol with a bunch of optional methods to let you know about events like when a row is selected, or when the table view enters edit mode.

Table views also have another property called dataSource – you can set it to a class that conforms to `UITableViewDataSource`. The difference is instead of notifying this class about events, the table view asks it for data – like how many rows to display, and what should be displayed in each row.
The delegate is optional, but the dataSource is required. 

# Creating TableViews
* Class to conform to `UITableViewDelegate` and `UITableViewDataSource` protocols
```
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource { ... }
```

* Implement the following methods:
```
// Tells the data source to return the number of rows in a given section of a table view. (required)
func tableView(tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
  return cellContent.count
}

// Asks the data source for a cell to insert in a particular location of the table view. (required)
func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
  return UITableViewCell
}

// Tells the delegate that the specified row is now selected
func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
}
```

* Typical implementation for cellForRowAtIndexPath:
```
func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
  let cell = UITableViewCell(style: UITableViewCellStyle.Default, reuseIdentifier: "Cell")

  //populate the cell label text property with contents
  cell.textLabel?.text = cellContent[indexPath.row]
  return cell
}
```
* Not that the `reuseIdentifier: "Cell"` references cell style template defined in interface builder.

* From storyboard interface builder - add a `Table View` from the Object Library to the `View Controller`.

* Interface builder attribute inspect - add _Prototype Cells_, select cell, specify the `Identifier' eg. "Cell"

* Open up View Controller Scene.  Right click on the Table View and attach outlets to the View Controller.  View Controller now will handle source and delegate control.

* If you need to reload data into a Table View your will need create a TableView outlet.  From there make a call to `reloadData()`.  Eg. Causes data to be reloaded when slider is moved.
```
@IBOutlet var table: UITableView!

@IBAction func sliderMoved(sender: AnyObject) {
 table.reloadData()        
}
```

Also, you can override the viewDidAppear for when the view appears
```
override func viewDidAppear(animated: Bool) {
  table.reloadData()
}
```

Note, if all you are needing is a Table view object it's possible just to use a TableViewController setup.

# NSUserDefaults
With the NSUserDefaults class, you can save settings and properties related to application or user data. For example, you could save a profile image set by the user or a default color scheme for the application. The objects will be saved in what is known as the iOS “defaults system”. The iOS defaults system is available throughout all of the code in your app, and any data saved to the defaults system will persist through application sessions.

```
// Eg. we can define a user "name" setting as set this to "Bob"
NSUserDefaults.standardUserDefaults().setObject("Bob", forKey: "name")

// We can retrieve the user name
var name = NSUserDefaults.standardUserDefaults().objectForKey("name")! as String
```
Note that NSUserDefaults returns a optional type AnyObject? that we need to cast (in the above example case as String).  With NSUserDefaults you can save objects from the following class types:

* NSData
* NSString
* NSNumber
* NSDate
* NSArray
* NSDictionary

# Keyboard Management

Steps to close out keyboard after use.

* Class needs to conform to `UITextFieldDelegate`
```
class ViewController: UIViewController, UITextFieldDelegate { ... }
```

* Tell the var text: UITextField! that the view controller is the delegate
```
override func viewDidLoad() {
  super.viewDidLoad()
  // Do any additional setup after loading the view, typically from a nib.
        
  self.text.delegate = self
}
```

* Keyboard ends when selecting anywhere on the view.
```
override func touchesBegan(touches: NSSet, withEvent event: UIEvent) {        
  self.view.endEditing(true)        
}
```

* Keyboard ends when the 'Return' is pressed.
```
func textFieldShouldReturn(textField: UITextField!) -> Bool {
        
  textField.resignFirstResponder()
        
  return true
}
```

# Segues
Specifies a transition from one view to another.

Steps to add a segue:
* Add View Controllers via the story board.
* Ctrl-Click from View Controller A to B.
* You can adjust segue type.  Eg. Push navigation is designed for a drill-down interface, where you’re providing more information about whatever the user selected. Adding an item, on the other hand, is a modal operation—the user performs an action that’s complete and self-contained, and then returns from that scene to the main navigation. The appropriate method of presentation for this type of scene is a modal segue.  For more details see <https://developer.apple.com/library/ios/recipes/xcode_help-IB_storyboard/chapters/StoryboardSegue.html>

### Unwind Segues
* The method of presentation for this type of scene needs to be setup as a modal segue.
* In the view controller that is being unwind to needs to have the following function defined:
```
@IBAction func unwindToObjectives(segue: UIStoryboardSegue) {
}
```
* Connect the buttons to the Exit icon in the dock of the scene.
* You may need to uncomment and implement the `prepareForSegue` function e.g. to store/pass data across
```
override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        // Get the new view controller using segue.destinationViewController.
        // Pass the selected object to the new view controller.
        
        // only do something if the save button is pressed
        if let buttonType = sender as? UIBarButtonItem {
            if buttonType != self.saveButton {
                return
            }
            else {
                if (!toDoItemText.text.isEmpty) { toDoList.append(toDoItemText.text) }
            }
        }
        
    }
```

### Passing variable across View Controllers
* In the receiving ViewControllerR setup a holding variable
```
    // holding variable
    var receivingVariable: String?
   
    override init() {
        super.init()
    }

    required init(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
    }
```
* In sending ViewControllerS under the `prepareForSegue` setup the destination VC and assign the variable to be passed to the holding variable defined above
```
 override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        // Get the new view controller using segue.destinationViewController.
        // Pass the selected object to the new view controller.
        if (segue.identifier == "<identifier>") {
          var destinationVC = segue.destinationViewController as ViewControllerR 
          destinationVC.receivingVariable = <some variable>
        }
}
```
* you should be able to access the value in ViewControllerR from receivingVariable now

# Setting up Custom ViewControllers
* Drag and Drop ViewControllers onto storyboard from object library
* File > New > File... > Coca Touch Class
* ViewController Identity Inspector set the Custom Class to the coca touch class defined above

# Navigation Controllers
Allows you to transition back and forward through a series of view controllers.

* Select on a view controller. 
* Editor > Embed In > Navigation Controller 