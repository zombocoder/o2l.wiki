
## Introduction

**O²L** (Object-to-Language) is a modern object-oriented programming language that revolutionizes software development by treating everything as an object. Built with C++23, O²L eliminates primitives and null values while providing comprehensive object-oriented programming capabilities.

## 🌟 Core Philosophy

### Everything is an Object
In O²L, there are no primitives. Numbers, booleans, strings—everything is an object with methods and behaviors. This creates a unified, consistent programming model:

```o2l
# Numbers are objects with methods
result: Int = 42.abs()
formatted: Text = 3.14.toString()

# Text objects have 48 comprehensive methods
message: Text = "hello world"
capitalized: Text = message.capitalize()
length: Int = message.length()
```

### Immutability by Design
All objects in O²L are immutable. Once created, an object's state cannot be changed, eliminating:
- Race conditions
- Unexpected side effects
- Shared mutable state bugs
- Complex memory management issues

### Null Safety
O²L eliminates null pointer exceptions entirely. Optional values are handled through explicit `Optional<T>` types:

```o2l
# No null - use Optional instead
maybeValue: Optional<Int> = findValue()
if (maybeValue.isPresent()) {
    value: Int = maybeValue.get()
    System.println("Found: %d", value)
}
```

### Dual Mutability System
O²L implements a sophisticated mutability model:

- **Object Properties**: Immutable after initialization (accessed via `this.property`)
- **Method Variables**: Mutable within method scope (standard variable assignments)

```o2l
Object Calculator {
    property initialValue: Int  # Immutable property
    
    constructor(value: Int) {
        this.initialValue = value  # ✅ Initialization allowed
    }
    
    @external method compute(): Int {
        # ❌ this.initialValue = 100  # Error: Cannot reassign property
        
        # ✅ Method variables are mutable
        result: Int = this.initialValue
        result = result * 2  # ✅ Reassignment allowed
        result = result + 10 # ✅ Multiple reassignments allowed
        
        return result
    }
}
```

## 🏗 Language Features

### Advanced Type System
- **Records**: Immutable data structures with named fields
- **Enums**: Type-safe enumerated values with associated data
- **Protocols**: Interface-like contracts for behavior definition
- **Collections**: Built-in List, Map, and Set types with comprehensive methods

### Foreign Function Interface (FFI)
Complete FFI system enabling seamless C library integration:

```o2l
import ffi

Object MathExample {
    @external method demonstrateSqrt(): Void {
        # Call C library function directly
        result: Double = ffi.call("libm.so", "sqrt", 16.0)
        System.println("sqrt(16.0) = %f", result)
    }
}
```

### Comprehensive Standard Library
- **HTTP Client/Server**: 30+ methods for web development
- **JSON Processing**: 30+ methods with auto-detection parsing
- **URL Manipulation**: 26 methods for URL parsing and construction
- **Regular Expressions**: 12 methods for pattern matching
- **Math Library**: 40+ mathematical functions
- **DateTime Library**: 65+ functions for date/time operations
- **Text Processing**: 48 methods for string manipulation
- **Filesystem Operations**: Complete file/directory management

### Modern Control Flow
```o2l
# Comprehensive conditional logic
if (condition) {
    # handle case
} else if (anotherCondition) {
    # handle another case  
} else {
    # default case
}

# While loops for iteration
counter: Int = 0
while (counter < 10) {
    System.println("Count: %d", counter)
    counter = counter + 1
}

# Exception handling
try {
    riskyOperation()
} catch (error: Error) {
    System.println("Error: %s", error.getMessage())
} finally {
    cleanup()
}
```

### Module System
Flexible import/export system with package support:

```o2l
# Single imports
import system.io
import math.constants

# Wildcard imports  
import mypackage.*

# Selective imports
from http.client import get, post
```

## 🎯 Design Goals

1. **Safety**: Eliminate null pointer exceptions and memory safety issues
2. **Consistency**: Everything follows the same object-oriented patterns
3. **Expressiveness**: Rich syntax that reads naturally
4. **Interoperability**: Seamless integration with existing C libraries
5. **Performance**: Efficient runtime with minimal overhead
6. **Maintainability**: Clear, predictable code structure

## 🚀 Getting Started

The simplest O²L program demonstrates the core concepts:

```o2l
Object HelloWorld {
    @external method main(): Void {
        System.println("Hello, O²L World!")
    }
}
```

Key observations:
- Everything is encapsulated in objects
- Methods use `@external` annotation for public access
- `System.println` is a method call on the System object
- Strong typing with explicit return types

## 📊 Language Statistics

- **Version**: 0.0.1 (Active Development)
- **Implementation**: C++23
- **Test Coverage**: 445+ passing tests
- **Standard Library**: 200+ built-in methods across all libraries
- **File Extension**: `.obq` (Object Query)
- **License**: Apache 2.0

## 🔮 Future Roadmap

- Generics and type parameters
- Async/await for concurrent programming  
- Package manager and ecosystem tools
- IDE integration and language server enhancements
- Performance optimizations and JIT compilation
- Additional standard library modules

---

*O²L represents the next evolution in object-oriented programming, combining the safety of functional languages with the expressiveness of modern object systems.*