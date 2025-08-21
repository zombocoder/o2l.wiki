# Getting Started

## Installation

### Prerequisites

Before installing O²L, ensure you have:
- **C++23 compatible compiler**: GCC 12+, Clang 15+, or MSVC 19.35+
- **CMake**: Version 3.20 or higher
- **Git**: For cloning the repository
- **libffi**: For FFI functionality (optional but recommended)

### Building from Source

#### Linux/macOS
```bash
# Clone the repository
git clone https://github.com/zombocoder/o2l.git
cd o2l

# Install dependencies (Ubuntu/Debian)
sudo apt update
sudo apt install build-essential cmake libffi-dev pkg-config

# Install dependencies (macOS with Homebrew)
brew install cmake libffi pkg-config

# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Build the interpreter
make -j$(nproc)

# The o2l executable will be in build/bin/
```

#### Windows
```cmd
# Clone the repository
git clone https://github.com/zombocoder/o2l.git
cd o2l

# Create build directory  
mkdir build
cd build

# Configure with CMake (adjust generator as needed)
cmake .. -G "Visual Studio 17 2022"

# Build (or open the solution in Visual Studio)
cmake --build . --config Release

# The o2l.exe will be in build/bin/Release/
```

### Installation Verification

Test your installation:
```bash
# Check version
./o2l --version

# Run the test suite
./o2l test

# Run a simple example
./o2l run ../examples/hello.obq
```

## Your First O²L Program

### Hello World

Create a file called `hello.obq`:

```o2l
Object HelloWorld {
    @external method main(): Void {
        System.println("Hello, O²L World!")
    }
}
```

Run it:
```bash
o2l run hello.obq
```

Output:
```
Hello, O²L World!
```

### Understanding the Structure

Let's break down this simple program:

1. **Object Declaration**: `Object HelloWorld` - Everything in O²L is an object
2. **Method Definition**: `@external method main(): Void` - The entry point method
3. **System Call**: `System.println(...)` - Built-in system functionality
4. **Type Safety**: `Void` - Explicit return type specification

## Basic Concepts

### Variables and Types

```o2l
Object VariableExample {
    @external method demonstrateVariables(): Void {
        # Basic types - all are objects
        name: Text = "Alice"
        age: Int = 25
        height: Double = 5.7
        isStudent: Bool = true
        
        # Collections
        numbers: List<Int> = [1, 2, 3, 4, 5]
        scores: Map<Text, Int> = {"Math": 95, "Science": 88}
        
        # Display values
        System.println("Name: %s, Age: %d", name, age)
        System.println("Height: %.1f, Student: %s", height, isStudent.toString())
        System.println("Numbers: %s", numbers.toString())
    }
}
```

### Object Properties and Methods

```o2l
Object Person {
    # Immutable properties (set only during construction)
    property name: Text
    property birthYear: Int
    
    constructor(personName: Text, year: Int) {
        this.name = personName
        this.birthYear = year
    }
    
    @external method getAge(): Int {
        currentYear: Int = 2024  # In real code, get from DateTime
        return currentYear - this.birthYear
    }
    
    @external method greet(): Void {
        age: Int = this.getAge()
        System.println("Hi, I'm %s and I'm %d years old", this.name, age)
    }
}

Object PersonExample {
    @external method main(): Void {
        person: Person = new Person("Bob", 1990)
        person.greet()
    }
}
```

### Control Flow

```o2l
Object ControlFlowExample {
    @external method demonstrateControlFlow(): Void {
        # Conditional statements
        score: Int = 85
        
        grade: Text = this.calculateGrade(score)
        System.println("Score %d = Grade %s", score, grade)
        
        # Loops
        this.countdown(5)
        
        # Working with collections
        numbers: List<Int> = [1, 2, 3, 4, 5]
        sum: Int = this.sumNumbers(numbers)
        System.println("Sum: %d", sum)
    }
    
    method calculateGrade(score: Int): Text {
        if (score >= 90) {
            return "A"
        } else if (score >= 80) {
            return "B"
        } else if (score >= 70) {
            return "C"
        } else if (score >= 60) {
            return "D"
        } else {
            return "F"
        }
    }
    
    method countdown(start: Int): Void {
        counter: Int = start
        
        while (counter > 0) {
            System.println("Count: %d", counter)
            counter = counter - 1
        }
        
        System.println("Done!")
    }
    
    method sumNumbers(numbers: List<Int>): Int {
        sum: Int = 0
        index: Int = 0
        
        while (index < numbers.size()) {
            sum = sum + numbers.get(index)
            index = index + 1
        }
        
        return sum
    }
}
```

## Working with Collections

### Lists

```o2l
Object ListExample {
    @external method useLists(): Void {
        # Creating lists
        fruits: List<Text> = ["apple", "banana", "cherry"]
        numbers: List<Int> = []  # Empty list
        
        # Adding elements (returns new list - immutable!)
        moreFruits: List<Text> = fruits.add("date")
        evenMoreFruits: List<Text> = moreFruits.add("elderberry")
        
        # Accessing elements
        first: Text = fruits.first()      # "apple"
        second: Text = fruits.get(1)      # "banana"
        last: Text = fruits.last()        # "cherry"
        
        # List information
        size: Int = fruits.size()         # 3
        empty: Bool = fruits.isEmpty()    # false
        hasApple: Bool = fruits.contains("apple")  # true
        
        # Iteration
        System.println("Fruits:")
        iterator: Iterator<Text> = fruits.iterator()
        while (iterator.hasNext()) {
            fruit: Text = iterator.next()
            System.println("- %s", fruit)
        }
    }
}
```

### Maps

```o2l
Object MapExample {
    @external method useMaps(): Void {
        # Creating maps
        ages: Map<Text, Int> = {
            "Alice": 25,
            "Bob": 30,
            "Charlie": 35
        }
        
        # Accessing values
        aliceAge: Int = ages.get("Alice")      # 25
        hasCarol: Bool = ages.containsKey("Carol")  # false
        
        # Adding/updating (returns new map)
        withCarol: Map<Text, Int> = ages.put("Carol", 28)
        
        # Getting all keys and values
        names: Set<Text> = ages.keySet()
        allAges: List<Int> = ages.values()
        
        # Iteration
        System.println("Ages:")
        nameIterator: Iterator<Text> = names.iterator()
        while (nameIterator.hasNext()) {
            name: Text = nameIterator.next()
            age: Int = ages.get(name)
            System.println("%s is %d years old", name, age)
        }
    }
}
```

## Error Handling

```o2l
Object ErrorHandlingExample {
    @external method demonstrateErrorHandling(): Void {
        try {
            result: Double = this.divide(10.0, 2.0)
            System.println("10.0 / 2.0 = %.1f", result)
            
            # This will throw an exception
            badResult: Double = this.divide(10.0, 0.0)
            
        } catch (error: DivisionByZeroError) {
            System.println("Cannot divide by zero!")
        } catch (error: Error) {
            System.println("Unexpected error: %s", error.getMessage())
        } finally {
            System.println("Division operation completed")
        }
    }
    
    method divide(a: Double, b: Double): Double {
        if (b == 0.0) {
            throw new DivisionByZeroError("Division by zero attempted")
        }
        return a / b
    }
}
```

## Working with Text

O²L's Text type provides 48 comprehensive methods:

```o2l
Object TextExample {
    @external method demonstrateTextMethods(): Void {
        text: Text = "  Hello, O²L Programming!  "
        
        # Basic information
        length: Int = text.length()                    # 26
        empty: Bool = text.isEmpty()                   # false
        
        # Case operations
        upper: Text = text.toUpperCase()               # "  HELLO, O²L PROGRAMMING!  "
        lower: Text = text.toLowerCase()               # "  hello, o²l programming!  "
        title: Text = text.trim().toTitleCase()        # "Hello, O²l Programming!"
        
        # Trimming and cleaning
        clean: Text = text.trim()                      # "Hello, O²L Programming!"
        leftTrim: Text = text.trimLeft()               # "Hello, O²L Programming!  "
        
        # Searching
        hasO2L: Bool = text.contains("O²L")            # true
        position: Int = text.indexOf("Programming")     # 15
        
        # Substring operations
        greeting: Text = clean.substring(0, 5)         # "Hello"
        language: Text = clean.substring(7, 10)        # "O²L"
        
        # Replacement
        replaced: Text = clean.replace("O²L", "Object-to-Language")
        
        # Splitting
        words: List<Text> = clean.split(" ")           # ["Hello,", "O²L", "Programming!"]
        
        System.println("Original: '%s'", text)
        System.println("Clean: '%s'", clean)  
        System.println("Words: %s", words.toString())
        System.println("Replaced: %s", replaced)
    }
}
```

## File I/O

```o2l
import system.io

Object FileIOExample {
    @external method demonstrateFileIO(): Void {
        filename: Text = "example.txt"
        content: Text = "Hello from O²L!\nThis is a test file.\n"
        
        # Write to file
        io.writeFile(filename, content)
        System.println("Written to %s", filename)
        
        # Read from file
        if (io.fileExists(filename)) {
            readContent: Text = io.readFile(filename)
            System.println("File contents:")
            System.println(readContent)
            
            # Read as lines
            lines: List<Text> = io.readLines(filename)
            System.println("Line count: %d", lines.size())
            
            # File information
            size: Long = io.fileSize(filename)
            System.println("File size: %d bytes", size)
        }
        
        # Append to file
        io.appendFile(filename, "Appended line\n")
        
        # Clean up
        if (io.fileExists(filename)) {
            io.deleteFile(filename)
            System.println("Cleaned up %s", filename)
        }
    }
}
```

## Import System

### Using Standard Libraries

```o2l
import system.io
import math
import datetime

Object ImportExample {
    @external method useImportedLibraries(): Void {
        # Using system.io
        io.println("Hello from imported IO!")
        
        # Using math
        result: Double = math.sqrt(16.0)
        pi: Double = math.PI
        System.println("sqrt(16) = %.1f, π = %.5f", result, pi)
        
        # Using datetime
        now: DateTime = datetime.now()
        formatted: Text = now.format("yyyy-MM-dd HH:mm:ss")
        System.println("Current time: %s", formatted)
    }
}
```

### Creating Your Own Modules

Create `MathUtils.obq`:
```o2l
Object MathUtils {
    @external method square(x: Double): Double {
        return x * x
    }
    
    @external method cube(x: Double): Double {
        return x * x * x
    }
    
    @external method factorial(n: Int): Long {
        if (n <= 1) {
            return 1
        }
        return n.toLong() * this.factorial(n - 1)
    }
}
```

Use it in `Calculator.obq`:
```o2l
import MathUtils

Object Calculator {
    @external method main(): Void {
        utils: MathUtils = new MathUtils()
        
        square: Double = utils.square(5.0)      # 25.0
        cube: Double = utils.cube(3.0)          # 27.0
        fact: Long = utils.factorial(5)         # 120
        
        System.println("5² = %.0f", square)
        System.println("3³ = %.0f", cube)
        System.println("5! = %d", fact)
    }
}
```

## Next Steps

Now that you understand the basics:

1. **Explore Examples**: Look at the `examples/` directory for more complex programs
2. **Read Documentation**: Check out the other wiki pages for advanced topics
3. **Build Something**: Create your own O²L project
4. **Join the Community**: Contribute to the project or ask questions

### Recommended Reading Order

1. [Language Overview](Language-Overview.md) - Complete language introduction
2. [Syntax Guide](Syntax-Guide.md) - Detailed syntax reference
3. [Type System](Type-System.md) - Understanding O²L's type system
4. [Standard Library](Standard-Library.md) - Built-in functionality
5. [FFI Integration](FFI-Integration.md) - Native code integration

### Practice Projects

Try building these to reinforce your learning:

1. **Calculator**: Basic arithmetic with error handling
2. **Todo List**: File-based task management
3. **Text Processor**: File reading/writing with text manipulation
4. **Simple Web Server**: HTTP server with basic routing
5. **Data Analyzer**: CSV/JSON processing with mathematical operations

Welcome to O²L programming! 🚀