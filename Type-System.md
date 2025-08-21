## Overview

O²L features a strong, statically-typed system where everything is an object. The type system is designed to prevent common programming errors while providing expressive power for complex applications.

## Core Principles

### Everything is an Object
In O²L, all values are objects with methods and behaviors. There are no primitive types:

```o2l
Object TypeDemonstration {
    @external method showObjectNature(): Void {
        # Numbers are objects
        number: Int = 42
        absolute: Int = number.abs()
        text: Text = number.toString()
        
        # Booleans are objects
        flag: Bool = true
        negated: Bool = flag.not()
        
        # Text objects with rich methods
        message: Text = "hello world"
        length: Int = message.length()
        upper: Text = message.toUpperCase()
    }
}
```

### Strong Static Typing
All variables, parameters, and return values must have explicit types:

```o2l
Object StrongTyping {
    property count: Int  # Property type required
    
    # Parameter and return types required
    @external method calculate(input: Double, factor: Int): Double {
        result: Double = input * factor  # Variable type required
        return result
    }
}
```

### Type Safety
O²L prevents type-related errors at compile time:

```o2l
Object TypeSafety {
    @external method demonstrate(): Void {
        number: Int = 42
        text: Text = "hello"
        
        # ❌ Compile-time errors:
        # number = "string"     # Cannot assign Text to Int
        # text = 123            # Cannot assign Int to Text
        # result = number + text # Cannot add Int and Text
        
        # ✅ Correct type conversions:
        numberAsText: Text = number.toString()
        textLength: Int = text.length()
    }
}
```

## Basic Types

### Numeric Types

#### Int (Integer)
32-bit signed integers with comprehensive methods:

```o2l
Object IntegerExample {
    @external method useIntegers(): Void {
        value: Int = -42
        
        # Mathematical methods
        absolute: Int = value.abs()        # 42
        power: Int = value.pow(2)          # 1764 (42²)
        gcd: Int = value.gcd(14)           # 14
        
        # Conversion methods  
        asDouble: Double = value.toDouble()  # -42.0
        asText: Text = value.toString()      # "-42"
        
        # Comparison methods
        isPositive: Bool = value.isPositive()  # false
        isEven: Bool = value.isEven()          # true
        
        # Range methods
        clamped: Int = value.clamp(0, 100)     # 0 (clamped to range)
    }
}
```

#### Long
64-bit signed integers for larger values:

```o2l
Object LongExample {
    @external method useLongs(): Void {
        bigNumber: Long = 9223372036854775807  # Max Long value
        
        factorial: Long = this.calculateFactorial(20)
        timestamp: Long = System.currentTimeMillis()
        
        # Long-specific operations
        bits: Int = bigNumber.bitCount()
        hex: Text = bigNumber.toHexString()
    }
    
    method calculateFactorial(n: Int): Long {
        if (n <= 1) {
            return 1
        }
        return n.toLong() * this.calculateFactorial(n - 1)
    }
}
```

#### Double
64-bit floating-point numbers with mathematical functions:

```o2l
import math

Object DoubleExample {
    @external method useDoubles(): Void {
        pi: Double = 3.14159265359
        
        # Mathematical methods
        rounded: Double = pi.round(2)          # 3.14
        ceiling: Double = pi.ceil()            # 4.0
        floor: Double = pi.floor()             # 3.0
        
        # Trigonometric functions (from math library)
        sine: Double = math.sin(pi / 2)        # 1.0
        cosine: Double = math.cos(0.0)         # 1.0
        tangent: Double = math.tan(pi / 4)     # ~1.0
        
        # Logarithmic functions
        natural: Double = math.log(math.E)     # 1.0
        base10: Double = math.log10(100.0)     # 2.0
        
        # Validation
        isFinite: Bool = pi.isFinite()         # true
        isNaN: Bool = (0.0 / 0.0).isNaN()     # true
    }
}
```

### Text Type
Rich string objects with 48 comprehensive methods:

```o2l
Object TextExample {
    @external method demonstrateTextMethods(): Void {
        text: Text = "  Hello, O²L World!  "
        
        # Basic properties
        length: Int = text.length()                    # 20
        empty: Bool = text.isEmpty()                   # false
        
        # Case conversion
        upper: Text = text.toUpperCase()               # "  HELLO, O²L WORLD!  "
        lower: Text = text.toLowerCase()               # "  hello, o²l world!  "
        title: Text = text.toTitleCase()               # "  Hello, O²l World!  "
        
        # Trimming and padding
        trimmed: Text = text.trim()                    # "Hello, O²L World!"
        leftTrim: Text = text.trimLeft()               # "Hello, O²L World!  "
        padded: Text = "test".padLeft(10, '0')         # "000000test"
        
        # Searching and matching
        contains: Bool = text.contains("O²L")          # true
        startsWith: Bool = text.startsWith("  Hello")  # true
        endsWith: Bool = text.endsWith("!  ")          # true
        indexOf: Int = text.indexOf("World")           # 13
        
        # Substring operations
        sub: Text = text.substring(2, 7)               # "Hello"
        left: Text = text.left(5)                      # "  Hel"
        right: Text = text.right(8)                    # "World!  "
        
        # Replacement
        replaced: Text = text.replace("World", "Universe")
        removedSpaces: Text = text.replace(" ", "")
        
        # Splitting and joining
        words: List<Text> = trimmed.split(" ")         # ["Hello,", "O²L", "World!"]
        joined: Text = words.join(" | ")               # "Hello, | O²L | World!"
        
        # Validation
        isDigit: Bool = "123".isDigit()                # true
        isAlpha: Bool = "Hello".isAlpha()              # true
        isAlphaNumeric: Bool = "Hello123".isAlphaNumeric() # true
        isEmail: Bool = "user@example.com".isValidEmail()  # true
        isUrl: Bool = "https://example.com".isValidUrl()   # true
        
        # Advanced formatting
        reversed: Text = "hello".reverse()             # "olleh"
        repeated: Text = "abc".repeat(3)               # "abcabcabc"
        capitalized: Text = "hello world".capitalize() # "Hello world"
    }
}
```

### Boolean Type
Logical values with utility methods:

```o2l
Object BooleanExample {
    @external method useBooleans(): Void {
        flag: Bool = true
        condition: Bool = false
        
        # Logical operations
        negated: Bool = flag.not()           # false
        anded: Bool = flag.and(condition)    # false  
        ored: Bool = flag.or(condition)      # true
        xored: Bool = flag.xor(condition)    # true
        
        # Conversions
        asText: Text = flag.toString()       # "true"
        asInt: Int = flag.toInt()           # 1 (true=1, false=0)
        
        # Conditional values
        value: Text = flag.ifTrue("Yes", "No")  # "Yes"
        result: Int = condition.ifTrue(1, 0)     # 0
    }
}
```

### Character Type
Single Unicode character objects:

```o2l
Object CharacterExample {
    @external method useCharacters(): Void {
        ch: Char = 'A'
        digit: Char = '7'
        space: Char = ' '
        
        # Character classification
        isLetter: Bool = ch.isLetter()       # true
        isDigit: Bool = digit.isDigit()      # true
        isWhitespace: Bool = space.isWhitespace() # true
        isUpperCase: Bool = ch.isUpperCase() # true
        
        # Case conversion
        lower: Char = ch.toLowerCase()       # 'a'
        upper: Char = 'z'.toUpperCase()      # 'Z'
        
        # ASCII and Unicode
        ascii: Int = ch.toAscii()           # 65
        unicode: Int = ch.toUnicode()       # 65
        fromAscii: Char = Char.fromAscii(66) # 'B'
        
        # String conversion
        asText: Text = ch.toString()         # "A"
    }
}
```

## Collection Types

### List<T>
Ordered, indexable collections with comprehensive methods:

```o2l
Object ListExample {
    @external method useLists(): Void {
        # Creation
        numbers: List<Int> = [1, 2, 3, 4, 5]
        empty: List<Text> = []
        
        # Basic operations
        size: Int = numbers.size()           # 5
        isEmpty: Bool = numbers.isEmpty()    # false
        first: Int = numbers.first()         # 1
        last: Int = numbers.last()          # 5
        
        # Access and modification (returns new list)
        element: Int = numbers.get(2)        # 3
        added: List<Int> = numbers.add(6)    # [1, 2, 3, 4, 5, 6]
        inserted: List<Int> = numbers.insert(0, 0) # [0, 1, 2, 3, 4, 5]
        removed: List<Int> = numbers.remove(2)     # [1, 2, 4, 5]
        
        # Searching
        contains: Bool = numbers.contains(3)  # true
        indexOf: Int = numbers.indexOf(4)     # 3
        
        # Sublists
        sublist: List<Int> = numbers.sublist(1, 3) # [2, 3]
        reversed: List<Int> = numbers.reverse()     # [5, 4, 3, 2, 1]
        
        # Functional operations
        doubled: List<Int> = numbers.map((x: Int) -> x * 2)
        evens: List<Int> = numbers.filter((x: Int) -> x % 2 == 0)
        sum: Int = numbers.reduce(0, (acc: Int, x: Int) -> acc + x)
        
        # Iteration
        iterator: Iterator<Int> = numbers.iterator()
        while (iterator.hasNext()) {
            value: Int = iterator.next()
            System.println("Value: %d", value)
        }
    }
}
```

### Map<K, V>
Key-value associations with type-safe operations:

```o2l
Object MapExample {
    @external method useMaps(): Void {
        # Creation
        ages: Map<Text, Int> = {"Alice": 25, "Bob": 30, "Charlie": 35}
        empty: Map<Text, Text> = {}
        
        # Basic operations
        size: Int = ages.size()              # 3
        isEmpty: Bool = ages.isEmpty()       # false
        
        # Access and modification (returns new map)
        aliceAge: Int = ages.get("Alice")    # 25
        hasAlice: Bool = ages.containsKey("Alice")  # true
        hasAge30: Bool = ages.containsValue(30)     # true
        
        # Adding and removing (returns new map)
        withDave: Map<Text, Int> = ages.put("Dave", 40)
        withoutBob: Map<Text, Int> = ages.remove("Bob")
        
        # Bulk operations
        keys: Set<Text> = ages.keySet()      # {"Alice", "Bob", "Charlie"}
        values: List<Int> = ages.values()    # [25, 30, 35]
        entries: List<Entry<Text, Int>> = ages.entrySet()
        
        # Iteration
        keyIterator: Iterator<Text> = keys.iterator()
        while (keyIterator.hasNext()) {
            key: Text = keyIterator.next()
            value: Int = ages.get(key)
            System.println("%s is %d years old", key, value)
        }
        
        # Functional operations
        adults: Map<Text, Int> = ages.filter((k: Text, v: Int) -> v >= 18)
        incremented: Map<Text, Int> = ages.mapValues((v: Int) -> v + 1)
    }
}
```

### Set<T>
Unique element collections:

```o2l
Object SetExample {
    @external method useSets(): Void {
        # Creation (duplicates automatically removed)
        numbers: Set<Int> = {1, 2, 3, 3, 4, 5, 5}  # {1, 2, 3, 4, 5}
        
        # Basic operations
        size: Int = numbers.size()           # 5
        contains: Bool = numbers.contains(3) # true
        
        # Set operations (return new sets)
        added: Set<Int> = numbers.add(6)     # {1, 2, 3, 4, 5, 6}
        removed: Set<Int> = numbers.remove(1) # {2, 3, 4, 5}
        
        other: Set<Int> = {3, 4, 5, 6, 7}
        
        # Mathematical set operations
        union: Set<Int> = numbers.union(other)           # {1, 2, 3, 4, 5, 6, 7}
        intersection: Set<Int> = numbers.intersection(other) # {3, 4, 5}
        difference: Set<Int> = numbers.difference(other)     # {1, 2}
        
        # Subset operations
        isSubset: Bool = {1, 2}.isSubsetOf(numbers)      # true
        isSuperset: Bool = numbers.isSupersetOf({1, 2})  # true
        isDisjoint: Bool = {8, 9}.isDisjointFrom(numbers) # true
        
        # Conversion
        asList: List<Int> = numbers.toList()
        asArray: Array<Int> = numbers.toArray()
    }
}
```

## Optional Types

Handle potentially absent values safely without null pointers:

```o2l
Object OptionalExample {
    @external method useOptionals(): Void {
        # Creating optionals
        present: Optional<Int> = Optional.of(42)
        absent: Optional<Int> = Optional.empty()
        nullable: Optional<Text> = Optional.ofNullable(this.findName())
        
        # Checking presence
        hasValue: Bool = present.isPresent()  # true
        isEmpty: Bool = absent.isEmpty()      # true
        
        # Getting values safely
        if (present.isPresent()) {
            value: Int = present.get()        # 42
            System.println("Value: %d", value)
        }
        
        # Default values
        valueOrDefault: Int = absent.orElse(0)        # 0
        valueOrComputed: Int = absent.orElseGet(() -> this.computeDefault())
        
        # Transformation
        doubled: Optional<Int> = present.map((x: Int) -> x * 2)  # Optional.of(84)
        filtered: Optional<Int> = present.filter((x: Int) -> x > 0) # Optional.of(42)
        
        # Chaining operations
        result: Optional<Text> = present
            .filter((x: Int) -> x > 0)
            .map((x: Int) -> x.toString())
            .map((s: Text) -> "Value: " + s)
        
        if (result.isPresent()) {
            System.println(result.get())  # "Value: 42"
        }
    }
    
    method findName(): Text {
        # Simulated lookup that might return null
        return "John"  # or could return null
    }
    
    method computeDefault(): Int {
        return 100
    }
}
```

## Result Types

Handle operations that may fail with explicit error handling:

```o2l
Object ResultExample {
    @external method useResults(): Void {
        # Operations that return Result<T, Error>
        divisionResult: Result<Double, Error> = this.safeDivide(10.0, 2.0)
        parseResult: Result<Int, ParseError> = this.parseInt("42")
        
        # Check if successful
        if (divisionResult.isOk()) {
            value: Double = divisionResult.unwrap()  # 5.0
            System.println("Result: %.1f", value)
        } else {
            error: Error = divisionResult.unwrapError()
            System.println("Error: %s", error.getMessage())
        }
        
        # Transform results
        doubled: Result<Double, Error> = divisionResult.map((x: Double) -> x * 2)
        
        # Chain operations
        chainedResult: Result<Text, Error> = divisionResult
            .map((x: Double) -> x.toInt())
            .map((x: Int) -> x.toString())
        
        # Default values for errors
        safeValue: Double = divisionResult.unwrapOr(0.0)
        computedValue: Double = divisionResult.unwrapOrElse((e: Error) -> -1.0)
    }
    
    method safeDivide(a: Double, b: Double): Result<Double, Error> {
        if (b == 0.0) {
            return Result.error(new DivisionByZeroError("Cannot divide by zero"))
        }
        return Result.ok(a / b)
    }
    
    method parseInt(text: Text): Result<Int, ParseError> {
        try {
            value: Int = text.toInt()
            return Result.ok(value)
        } catch (error: NumberFormatException) {
            return Result.error(new ParseError("Invalid number format"))
        }
    }
}
```

## Custom Types

### Records
Immutable data structures with named fields:

```o2l
# Define record types
Record Point3D {
    x: Double
    y: Double  
    z: Double
}

Record Person {
    name: Text
    age: Int
    email: Text
    address: Address
}

Record Address {
    street: Text
    city: Text
    zipCode: Text
    country: Text
}

Object RecordUsage {
    @external method useRecords(): Void {
        # Create records
        origin: Point3D = Point3D{x: 0.0, y: 0.0, z: 0.0}
        point: Point3D = Point3D{x: 1.5, y: 2.3, z: -0.8}
        
        address: Address = Address{
            street: "123 Main St",
            city: "Springfield", 
            zipCode: "12345",
            country: "USA"
        }
        
        person: Person = Person{
            name: "Alice Johnson",
            age: 28,
            email: "alice@example.com", 
            address: address
        }
        
        # Access fields
        x: Double = point.x
        name: Text = person.name
        city: Text = person.address.city
        
        # Records are immutable - create new instances for changes
        movedPerson: Person = Person{
            name: person.name,
            age: person.age,
            email: person.email,
            address: Address{
                street: "456 Oak Ave",
                city: person.address.city,
                zipCode: person.address.zipCode,
                country: person.address.country
            }
        }
        
        # Built-in record methods
        personText: Text = person.toString()
        samePoint: Bool = origin.equals(Point3D{x: 0.0, y: 0.0, z: 0.0})
        hash: Int = person.hashCode()
    }
}
```

### Enums
Type-safe enumerated values:

```o2l
# Simple enums
Enum Status {
    PENDING,
    IN_PROGRESS, 
    COMPLETED,
    CANCELLED
}

Enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}

# Enums with associated data
Enum Result {
    SUCCESS(message: Text),
    ERROR(code: Int, message: Text),
    WARNING(message: Text)
}

Object EnumUsage {
    @external method useEnums(): Void {
        # Basic enum usage
        currentStatus: Status = Status.IN_PROGRESS
        taskPriority: Priority = Priority.HIGH
        
        # Enum comparison
        if (currentStatus == Status.IN_PROGRESS) {
            System.println("Task is being worked on")
        }
        
        # Enum with associated data
        success: Result = Result.SUCCESS("Operation completed")
        error: Result = Result.ERROR(404, "Not found")
        warning: Result = Result.WARNING("Deprecated method used")
        
        # Pattern matching on enums
        this.handleResult(success)
        this.handleResult(error)
        this.handleResult(warning)
        
        # Enum methods
        statusName: Text = currentStatus.toString()     # "IN_PROGRESS"
        allStatuses: List<Status> = Status.values()
        statusByName: Status = Status.valueOf("COMPLETED")
        ordinal: Int = Priority.HIGH.ordinal()         # 2
    }
    
    method handleResult(result: Result): Void {
        # Pattern matching (conceptual - actual syntax may vary)
        if (result.isSuccess()) {
            message: Text = result.getSuccessMessage()
            System.println("Success: %s", message)
        } else if (result.isError()) {
            code: Int = result.getErrorCode()
            message: Text = result.getErrorMessage()
            System.println("Error %d: %s", code, message)
        } else if (result.isWarning()) {
            message: Text = result.getWarningMessage()
            System.println("Warning: %s", message)
        }
    }
}
```

## Type Inference

O²L supports limited type inference in specific contexts:

```o2l
Object TypeInference {
    @external method demonstrateInference(): Void {
        # Explicit typing (required for variables)
        name: Text = "Alice"
        age: Int = 25
        
        # Method return type inference in some cases
        result: Text = this.getName()  # Return type inferred from method signature
        
        # Generic type inference
        numbers: List<Int> = [1, 2, 3]  # List type inferred from elements
        pairs: Map<Text, Int> = {"a": 1, "b": 2}  # Map types inferred
        
        # Lambda parameter type inference (when context is clear)
        doubled: List<Int> = numbers.map(x -> x * 2)  # x type inferred as Int
    }
    
    method getName(): Text {
        return "Alice"
    }
}
```

## Type Safety Features

### Compile-Time Checks
O²L prevents type errors at compile time:

```o2l
Object TypeSafetyDemo {
    @external method demonstrateSafety(): Void {
        text: Text = "hello"
        number: Int = 42
        
        # ❌ These would cause compile-time errors:
        # text = number           # Type mismatch
        # length: Int = text + 5  # Cannot add Text and Int
        # result: Text = text.charAt(number) # Wrong parameter type
        
        # ✅ Correct type-safe operations:
        length: Int = text.length()
        doubled: Int = number * 2
        charAt: Char = text.charAt(0)
        textNumber: Text = number.toString()
    }
}
```

### Generic Type Safety
Collections maintain type safety through generics:

```o2l
Object GenericSafety {
    @external method useGenerics(): Void {
        # Type-safe collections
        numbers: List<Int> = [1, 2, 3]
        names: List<Text> = ["Alice", "Bob"]
        
        # ❌ Compile-time error:
        # numbers.add("hello")  # Cannot add Text to List<Int>
        
        # ✅ Type-safe operations:
        numbers.add(4)        # OK: adding Int to List<Int>
        first: Int = numbers.get(0)  # Return type guaranteed to be Int
        
        # Generic methods maintain type safety
        doubled: List<Int> = numbers.map(x -> x * 2)
        filtered: List<Int> = numbers.filter(x -> x > 2)
    }
}
```

This comprehensive type system ensures both safety and expressiveness, making O²L programs robust and maintainable while providing rich functionality through object-oriented design.