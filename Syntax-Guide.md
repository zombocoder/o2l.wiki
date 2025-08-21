## Object Declaration

Every piece of code in O²L lives within an object. Objects are declared using the `Object` keyword:

```o2l
Object MyObject {
    # Object contents here
}
```

## Properties

Properties represent immutable object state and can only be set during construction:

```o2l
Object Person {
    property name: Text
    property age: Int
    property isActive: Bool
    
    constructor(personName: Text, personAge: Int) {
        this.name = personName
        this.age = personAge
        this.isActive = true
    }
}
```

### Property Rules
- Declared with `property name: Type` syntax
- Can only be assigned in constructors using `this.property = value`
- Cannot be reassigned after initialization
- Always accessed via `this.property` syntax

## Methods

Methods define object behavior. O²L supports several method types:

### External Methods
Public methods accessible from outside the object:

```o2l
Object Calculator {
    @external method add(a: Int, b: Int): Int {
        return a + b
    }
    
    @external method main(): Void {
        result: Int = this.add(5, 3)
        System.println("Result: %d", result)
    }
}
```

### Internal Methods
Private methods only accessible within the object:

```o2l
Object DataProcessor {
    method validateInput(input: Text): Bool {
        # Private validation logic
        return input.length() > 0
    }
    
    @external method processData(data: Text): Text {
        if (this.validateInput(data)) {
            return data.toUpperCase()
        }
        return ""
    }
}
```

### Method Parameters and Return Types
All methods must specify parameter types and return types:

```o2l
Object StringUtils {
    @external method formatMessage(template: Text, value: Int): Text {
        return template.replace("{}", value.toString())
    }
    
    @external method isEmpty(text: Text): Bool {
        return text.length() == 0
    }
    
    @external method printMessage(message: Text): Void {
        System.println(message)
    }
}
```

## Variables and Assignment

### Variable Declaration
Variables in methods are mutable and must specify their type:

```o2l
Object VariableExample {
    @external method demonstrateVariables(): Void {
        # Declaration with initialization
        counter: Int = 0
        message: Text = "Hello"
        isRunning: Bool = true
        
        # Reassignment is allowed for method variables
        counter = counter + 1
        message = message + " World"
        isRunning = false
        
        System.println("Counter: %d, Message: %s", counter, message)
    }
}
```

### Constants
Use `const` for immutable values:

```o2l
Object Constants {
    @external method useConstants(): Void {
        const PI: Double = 3.14159
        const MAX_USERS: Int = 1000
        const APP_NAME: Text = "O²L App"
        
        # ❌ PI = 3.14  # Error: Cannot reassign constant
        
        radius: Double = 5.0
        area: Double = PI * radius * radius
    }
}
```

## Data Types

### Basic Types
```o2l
Object TypeExamples {
    @external method showTypes(): Void {
        # Integer types
        smallNum: Int = 42
        bigNum: Long = 9999999999
        
        # Floating point types  
        price: Double = 29.99
        
        # Text (strings)
        name: Text = "O²L Language"
        
        # Boolean
        isValid: Bool = true
        
        # Character
        initial: Char = 'A'
    }
}
```

### Collection Types
```o2l
Object Collections {
    @external method useCollections(): Void {
        # Lists
        numbers: List<Int> = [1, 2, 3, 4, 5]
        names: List<Text> = ["Alice", "Bob", "Charlie"]
        
        # Maps
        ages: Map<Text, Int> = {"Alice": 25, "Bob": 30, "Charlie": 35}
        
        # Sets
        uniqueNumbers: Set<Int> = {1, 2, 3, 3, 4}  # Duplicates removed
        
        # Accessing elements
        firstNumber: Int = numbers.get(0)
        aliceAge: Int = ages.get("Alice")
        hasTwo: Bool = uniqueNumbers.contains(2)
    }
}
```

## Control Flow

### Conditional Statements
```o2l
Object ControlFlow {
    @external method conditionalExample(score: Int): Text {
        if (score >= 90) {
            return "Excellent"
        } else if (score >= 80) {
            return "Good"  
        } else if (score >= 70) {
            return "Average"
        } else {
            return "Needs Improvement"
        }
    }
}
```

### While Loops
```o2l
Object LoopExamples {
    @external method countDown(start: Int): Void {
        counter: Int = start
        
        while (counter > 0) {
            System.println("Count: %d", counter)
            counter = counter - 1
        }
        
        System.println("Done!")
    }
    
    @external method processItems(items: List<Text>): Void {
        index: Int = 0
        
        while (index < items.size()) {
            item: Text = items.get(index)
            System.println("Processing: %s", item)
            index = index + 1
        }
    }
}
```

### Iterator Pattern
```o2l
Object IteratorExample {
    @external method iterateList(numbers: List<Int>): Int {
        sum: Int = 0
        iterator: Iterator<Int> = numbers.iterator()
        
        while (iterator.hasNext()) {
            number: Int = iterator.next()
            sum = sum + number
        }
        
        return sum
    }
}
```

## Operators

### Arithmetic Operators
```o2l
Object MathOperations {
    @external method demonstrateOperators(a: Int, b: Int): Void {
        sum: Int = a + b         # Addition
        difference: Int = a - b  # Subtraction  
        product: Int = a * b     # Multiplication
        quotient: Int = a / b    # Division
        remainder: Int = a % b   # Modulo
        
        # Unary operators
        positive: Int = +a       # Unary plus
        negative: Int = -a       # Unary minus
    }
}
```

### Comparison Operators
```o2l
Object Comparisons {
    @external method compare(x: Int, y: Int): Void {
        equal: Bool = x == y      # Equality
        notEqual: Bool = x != y   # Inequality
        less: Bool = x < y        # Less than
        greater: Bool = x > y     # Greater than
        lessEqual: Bool = x <= y  # Less than or equal
        greaterEqual: Bool = x >= y # Greater than or equal
    }
}
```

### Logical Operators
```o2l
Object LogicalOperations {
    @external method testConditions(a: Bool, b: Bool): Void {
        andResult: Bool = a && b   # Logical AND (short-circuit)
        orResult: Bool = a || b    # Logical OR (short-circuit)  
        notResult: Bool = !a       # Logical NOT
        
        # Complex expressions with precedence
        complex: Bool = !a && (b || !a)
    }
}
```

## Exception Handling

```o2l
Object ErrorHandling {
    @external method safeOperation(value: Int): Int {
        try {
            # Risky operation
            result: Int = this.divide(100, value)
            return result
        } catch (error: DivisionByZeroError) {
            System.println("Cannot divide by zero!")
            return 0
        } catch (error: Error) {
            System.println("Unexpected error: %s", error.getMessage())
            return -1
        } finally {
            System.println("Operation completed")
        }
    }
    
    method divide(a: Int, b: Int): Int {
        if (b == 0) {
            throw new DivisionByZeroError("Division by zero")
        }
        return a / b
    }
}
```

## Import System

### Basic Imports
```o2l
# Single imports
import system.io
import math.constants
import json

# Use imported modules
Object ImportExample {
    @external method useImports(): Void {
        io.println("Hello World")
        pi: Double = constants.PI
        data: Map<Text, Any> = json.parse("{\"name\": \"O²L\"}")
    }
}
```

### Wildcard Imports
```o2l
# Import all exports from a module
import mypackage.*

Object WildcardExample {
    @external method useWildcard(): Void {
        # All exported items from mypackage are available
        helper: Helper = new Helper()
        result: Int = utility.calculate(10, 20)
    }
}
```

### Package Imports
```o2l
# Import from nested packages
import mypackage.subpackage.SpecialClass

Object PackageExample {
    @external method usePackageImport(): Void {
        special: SpecialClass = new SpecialClass()
        special.doSomething()
    }
}
```

## Comments

```o2l
Object CommentExample {
    # Single-line comment
    @external method demonstrateComments(): Void {
        # This is a single-line comment
        value: Int = 42  # End-of-line comment
        
        /*
         * This is a multi-line comment
         * that can span multiple lines
         * for detailed documentation
         */
        result: Text = value.toString()
    }
}
```

## String Interpolation and Formatting

```o2l
Object StringFormatting {
    @external method formatStrings(): Void {
        name: Text = "Alice"
        age: Int = 25
        score: Double = 98.5
        
        # Using System.println with format specifiers
        System.println("Name: %s, Age: %d, Score: %.1f", name, age, score)
        
        # String methods for formatting
        padded: Text = name.padLeft(10, ' ')
        upper: Text = name.toUpperCase()
        truncated: Text = name.substring(0, 3)
    }
}
```

## Record Types

Records are immutable data structures with named fields:

```o2l
Record Point {
    x: Double
    y: Double
}

Record Person {
    name: Text
    age: Int
    email: Text
}

Object RecordExample {
    @external method useRecords(): Void {
        # Create record instances
        origin: Point = Point{x: 0.0, y: 0.0}
        person: Person = Person{
            name: "John Doe", 
            age: 30, 
            email: "john@example.com"
        }
        
        # Access record fields
        x: Double = origin.x
        name: Text = person.name
        
        System.println("Point: (%.1f, %.1f)", origin.x, origin.y)
        System.println("Person: %s, %d years old", person.name, person.age)
    }
}
```

## Enum Types

Enums define a set of named constants:

```o2l
Enum Color {
    RED,
    GREEN, 
    BLUE
}

Enum Status {
    PENDING,
    IN_PROGRESS,
    COMPLETED,
    CANCELLED
}

Object EnumExample {
    @external method useEnums(): Void {
        favoriteColor: Color = Color.BLUE
        currentStatus: Status = Status.IN_PROGRESS
        
        # Enum comparison
        if (favoriteColor == Color.BLUE) {
            System.println("You like blue!")
        }
        
        # Pattern matching with enums
        this.processStatus(currentStatus)
    }
    
    method processStatus(status: Status): Void {
        if (status == Status.PENDING) {
            System.println("Waiting to start...")
        } else if (status == Status.IN_PROGRESS) {
            System.println("Work in progress...")
        } else if (status == Status.COMPLETED) {
            System.println("All done!")
        } else {
            System.println("Cancelled")
        }
    }
}
```

---

This syntax guide covers the essential O²L language constructs. For more advanced topics, see the specialized documentation pages in this wiki.