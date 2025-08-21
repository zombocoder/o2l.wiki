
## Overview

O²L provides a comprehensive Foreign Function Interface (FFI) system that enables seamless integration with C libraries and native code. The FFI system supports advanced type marshaling, automatic memory management, and cross-platform compatibility.

## Core Concepts

### What is FFI?

FFI allows O²L programs to call functions from native C libraries (.so, .dylib, .dll files) directly, enabling:
- Integration with system libraries
- Access to high-performance native code
- Utilization of existing C/C++ libraries
- Database connectivity (SQLite integration included)

### FFI Architecture

The O²L FFI system consists of:
- **FFI Engine**: Core FFI functionality and type marshaling
- **Type System**: Automatic conversion between O²L and C types
- **Memory Management**: Safe handling of native memory
- **Library Loading**: Dynamic library loading and symbol resolution

## Basic FFI Usage

### Simple Function Calls

```o2l
import ffi

Object BasicFFI {
    @external method demonstrateBasicFFI(): Void {
        # Call mathematical functions from libm (math library)
        result: Double = ffi.call("libm.so", "sqrt", 16.0)
        System.println("sqrt(16.0) = %.2f", result)  # 4.00
        
        sine: Double = ffi.call("libm.so", "sin", 1.5708)  # π/2
        System.println("sin(π/2) = %.2f", sine)     # 1.00
        
        power: Double = ffi.call("libm.so", "pow", 2.0, 8.0)
        System.println("pow(2.0, 8.0) = %.1f", power)  # 256.0
    }
}
```

### Type Marshaling

O²L automatically converts between O²L types and C types:

```o2l
import ffi

Object TypeMarshaling {
    @external method demonstrateTypeConversion(): Void {
        # Integer types
        intResult: Int = ffi.call("libc.so", "abs", -42)      # Int ↔ int
        longResult: Long = ffi.call("libc.so", "labs", -1000000) # Long ↔ long
        
        # Floating-point types
        floatResult: Float = ffi.call("libm.so", "fabsf", -3.14) # Float ↔ float
        doubleResult: Double = ffi.call("libm.so", "fabs", -2.718) # Double ↔ double
        
        # String handling (automatic C string conversion)
        length: Int = ffi.call("libc.so", "strlen", "Hello World") # Text ↔ char*
        
        # Boolean conversion
        isPositive: Bool = ffi.call("custom.so", "is_positive", 42) # Bool ↔ int (0/1)
    }
}
```

### Platform-Specific Libraries

```o2l
import ffi
import system

Object PlatformFFI {
    @external method usePlatformLibraries(): Void {
        osName: Text = system.getProperty("os.name")
        
        if (osName.contains("Windows")) {
            # Windows API calls
            result: Int = ffi.call("kernel32.dll", "GetCurrentProcessId")
            System.println("Process ID: %d", result)
            
        } else if (osName.contains("Mac")) {
            # macOS system calls
            result: Double = ffi.call("libm.dylib", "sqrt", 25.0)
            System.println("sqrt(25.0) = %.1f", result)
            
        } else {
            # Linux system calls
            pid: Int = ffi.call("libc.so.6", "getpid")
            System.println("Process ID: %d", pid)
        }
    }
}
```

## Advanced FFI Features

### Pointer Handling

```o2l
import ffi

Object PointerExample {
    @external method usePointers(): Void {
        # Allocate memory
        buffer: Pointer = ffi.malloc(1024)  # Allocate 1KB
        
        try {
            # Write data to memory
            ffi.writeInt(buffer, 0, 42)        # Write int at offset 0
            ffi.writeDouble(buffer, 8, 3.14)   # Write double at offset 8
            ffi.writeString(buffer, 16, "Hello") # Write string at offset 16
            
            # Read data back
            intValue: Int = ffi.readInt(buffer, 0)
            doubleValue: Double = ffi.readDouble(buffer, 8)
            stringValue: Text = ffi.readString(buffer, 16)
            
            System.println("Int: %d, Double: %.2f, String: %s", 
                         intValue, doubleValue, stringValue)
                         
        } finally {
            # Always free allocated memory
            ffi.free(buffer)
        }
    }
}
```

### Structure Handling

```o2l
import ffi

# Define C structure layout
Record Point3D {
    x: Double  # offset 0
    y: Double  # offset 8  
    z: Double  # offset 16
    # Total size: 24 bytes
}

Object StructureExample {
    @external method useStructures(): Void {
        # Create structure data
        point: Point3D = Point3D{x: 1.0, y: 2.0, z: 3.0}
        
        # Allocate memory for structure
        structPtr: Pointer = ffi.malloc(24)  # sizeof(Point3D)
        
        try {
            # Write structure to memory
            this.writePoint3D(structPtr, point)
            
            # Call C function with structure
            distance: Double = ffi.call("mathlib.so", "distance_from_origin", structPtr)
            System.println("Distance from origin: %.2f", distance)
            
            # Read modified structure back
            result: Point3D = this.readPoint3D(structPtr)
            System.println("Result: (%.1f, %.1f, %.1f)", result.x, result.y, result.z)
            
        } finally {
            ffi.free(structPtr)
        }
    }
    
    method writePoint3D(ptr: Pointer, point: Point3D): Void {
        ffi.writeDouble(ptr, 0, point.x)
        ffi.writeDouble(ptr, 8, point.y)
        ffi.writeDouble(ptr, 16, point.z)
    }
    
    method readPoint3D(ptr: Pointer): Point3D {
        x: Double = ffi.readDouble(ptr, 0)
        y: Double = ffi.readDouble(ptr, 8)
        z: Double = ffi.readDouble(ptr, 16)
        return Point3D{x: x, y: y, z: z}
    }
}
```

### Array Handling

```o2l
import ffi

Object ArrayExample {
    @external method useArrays(): Void {
        # Create O²L array
        numbers: List<Double> = [1.0, 2.0, 3.0, 4.0, 5.0]
        
        # Convert to C array
        arrayPtr: Pointer = ffi.arrayToPointer(numbers)
        size: Int = numbers.size()
        
        try {
            # Call C function with array
            sum: Double = ffi.call("mathlib.so", "sum_array", arrayPtr, size)
            System.println("Array sum: %.1f", sum)
            
            # Sort array using C qsort
            ffi.call("libc.so", "qsort", arrayPtr, size, 8, this.getCompareFunction())
            
            # Convert back to O²L array
            sortedNumbers: List<Double> = ffi.pointerToArray(arrayPtr, size, Double.class)
            System.println("Sorted: %s", sortedNumbers.toString())
            
        } finally {
            ffi.free(arrayPtr)
        }
    }
    
    method getCompareFunction(): FunctionPointer {
        # Create comparison function for qsort
        return ffi.createFunction((a: Pointer, b: Pointer) -> {
            valueA: Double = ffi.readDouble(a, 0)
            valueB: Double = ffi.readDouble(b, 0)
            
            if (valueA < valueB) {
                return -1
            } else if (valueA > valueB) {
                return 1
            } else {
                return 0
            }
        })
    }
}
```

## SQLite Integration

O²L includes built-in SQLite integration through FFI:

```o2l
import ffi.sqlite

Object SQLiteExample {
    @external method useSQLite(): Void {
        # Open database connection
        db: SQLiteConnection = sqlite.open("example.db")
        
        try {
            # Create table
            db.execute("""
                CREATE TABLE IF NOT EXISTS users (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    name TEXT NOT NULL,
                    email TEXT UNIQUE,
                    age INTEGER
                )
            """)
            
            # Insert data
            insertStmt: SQLiteStatement = db.prepare(
                "INSERT INTO users (name, email, age) VALUES (?, ?, ?)"
            )
            
            insertStmt.bind(1, "Alice Johnson")
            insertStmt.bind(2, "alice@example.com") 
            insertStmt.bind(3, 28)
            insertStmt.execute()
            insertStmt.close()
            
            # Query data
            queryStmt: SQLiteStatement = db.prepare(
                "SELECT id, name, email, age FROM users WHERE age > ?"
            )
            queryStmt.bind(1, 21)
            
            result: SQLiteResultSet = queryStmt.executeQuery()
            while (result.next()) {
                id: Int = result.getInt("id")
                name: Text = result.getString("name")
                email: Text = result.getString("email")
                age: Int = result.getInt("age")
                
                System.println("User %d: %s (%s), age %d", id, name, email, age)
            }
            
            queryStmt.close()
            
            # Transaction handling
            db.beginTransaction()
            try {
                db.execute("UPDATE users SET age = age + 1")
                db.execute("INSERT INTO users (name, email, age) VALUES ('Bob', 'bob@example.com', 35)")
                db.commit()
            } catch (error: SQLiteException) {
                db.rollback()
                System.println("Transaction failed: %s", error.getMessage())
            }
            
        } finally {
            db.close()
        }
    }
}
```

## Custom Library Integration

### Loading Custom Libraries

```o2l
import ffi

Object CustomLibraryExample {
    @external method loadCustomLibrary(): Void {
        # Load custom shared library
        libraryPath: Text = "./libs/custom_math.so"
        
        # Check if library exists and load it
        if (ffi.libraryExists(libraryPath)) {
            library: FFILibrary = ffi.loadLibrary(libraryPath)
            
            # Get function symbols
            addFunc: FFIFunction = library.getFunction("add_numbers")
            matrixMultiply: FFIFunction = library.getFunction("matrix_multiply")
            
            # Call functions
            result: Int = addFunc.call(Int.class, 15, 27)
            System.println("15 + 27 = %d", result)
            
            # Complex function with multiple parameters and return types
            matrix1: Pointer = this.createMatrix(2, 2, [1.0, 2.0, 3.0, 4.0])
            matrix2: Pointer = this.createMatrix(2, 2, [5.0, 6.0, 7.0, 8.0])
            resultMatrix: Pointer = ffi.malloc(32)  # 2x2 matrix of doubles
            
            try {
                success: Bool = matrixMultiply.call(Bool.class, 
                    matrix1, matrix2, resultMatrix, 2, 2)
                
                if (success) {
                    this.printMatrix(resultMatrix, 2, 2)
                }
            } finally {
                ffi.free(matrix1)
                ffi.free(matrix2)
                ffi.free(resultMatrix)
            }
            
            # Unload library when done
            library.unload()
        }
    }
    
    method createMatrix(rows: Int, cols: Int, values: List<Double>): Pointer {
        size: Int = rows * cols * 8  # doubles are 8 bytes
        matrix: Pointer = ffi.malloc(size)
        
        for (i: Int = 0; i < values.size(); i = i + 1) {
            ffi.writeDouble(matrix, i * 8, values.get(i))
        }
        
        return matrix
    }
    
    method printMatrix(matrix: Pointer, rows: Int, cols: Int): Void {
        for (i: Int = 0; i < rows; i = i + 1) {
            for (j: Int = 0; j < cols; j = j + 1) {
                offset: Int = (i * cols + j) * 8
                value: Double = ffi.readDouble(matrix, offset)
                System.printf("%.1f ", value)
            }
            System.println("")
        }
    }
}
```

### Callback Functions

```o2l
import ffi

Object CallbackExample {
    @external method useCallbacks(): Void {
        # Create callback function
        callback: FFICallback = ffi.createCallback(
            (value: Double) -> {
                System.println("Callback received: %.2f", value)
                return value * 2.0
            },
            Double.class,  # Return type
            [Double.class] # Parameter types
        )
        
        # Call C function that uses callback
        result: Double = ffi.call("mathlib.so", "apply_callback", callback, 5.0)
        System.println("Callback result: %.2f", result)  # Should be 10.0
        
        # More complex callback with multiple parameters
        sortCallback: FFICallback = ffi.createCallback(
            (a: Int, b: Int) -> {
                if (a < b) return -1
                else if (a > b) return 1
                else return 0
            },
            Int.class,
            [Int.class, Int.class]
        )
        
        # Use callback with C sorting function
        numbers: List<Int> = [5, 2, 8, 1, 9]
        arrayPtr: Pointer = ffi.arrayToPointer(numbers)
        
        try {
            ffi.call("libc.so", "qsort", arrayPtr, numbers.size(), 4, sortCallback)
            sorted: List<Int> = ffi.pointerToArray(arrayPtr, numbers.size(), Int.class)
            System.println("Sorted numbers: %s", sorted.toString())
        } finally {
            ffi.free(arrayPtr)
        }
    }
}
```

## Error Handling and Safety

### Memory Safety

```o2l
import ffi

Object MemorySafety {
    @external method demonstrateMemorySafety(): Void {
        buffer: Pointer = ffi.malloc(1024)
        
        try {
            # Safe memory operations with bounds checking
            if (ffi.isValidPointer(buffer)) {
                # Write within bounds
                for (i: Int = 0; i < 256; i = i + 1) {
                    offset: Int = i * 4
                    if (offset + 4 <= 1024) {  # Bounds check
                        ffi.writeInt(buffer, offset, i)
                    }
                }
                
                # Read back safely
                sum: Int = 0
                for (i: Int = 0; i < 256; i = i + 1) {
                    offset: Int = i * 4
                    if (offset + 4 <= 1024) {
                        sum = sum + ffi.readInt(buffer, offset)
                    }
                }
                
                System.println("Sum: %d", sum)
            }
        } catch (error: FFIException) {
            System.println("FFI Error: %s", error.getMessage())
        } finally {
            # Always free memory
            if (ffi.isValidPointer(buffer)) {
                ffi.free(buffer)
            }
        }
    }
}
```

### Error Handling

```o2l
import ffi

Object FFIErrorHandling {
    @external method handleFFIErrors(): Void {
        try {
            # This might fail if library doesn't exist
            result: Int = ffi.call("nonexistent.so", "some_function", 42)
        } catch (error: FFILibraryNotFoundException) {
            System.println("Library not found: %s", error.getMessage())
        } catch (error: FFIFunctionNotFoundException) {
            System.println("Function not found: %s", error.getMessage())
        } catch (error: FFITypeException) {
            System.println("Type conversion error: %s", error.getMessage())
        } catch (error: FFIMemoryException) {
            System.println("Memory error: %s", error.getMessage())
        } catch (error: FFIException) {
            System.println("General FFI error: %s", error.getMessage())
        }
        
        # Safe FFI calls with error checking
        libraryResult: Result<FFILibrary, FFIException> = ffi.safeLoadLibrary("mathlib.so")
        
        if (libraryResult.isOk()) {
            library: FFILibrary = libraryResult.unwrap()
            
            functionResult: Result<FFIFunction, FFIException> = library.safeGetFunction("sqrt")
            if (functionResult.isOk()) {
                sqrtFunc: FFIFunction = functionResult.unwrap()
                
                callResult: Result<Double, FFIException> = sqrtFunc.safeCall(Double.class, 16.0)
                if (callResult.isOk()) {
                    result: Double = callResult.unwrap()
                    System.println("sqrt(16.0) = %.1f", result)
                } else {
                    System.println("Function call failed: %s", callResult.unwrapError().getMessage())
                }
            }
        }
    }
}
```

## Performance Considerations

### Optimizing FFI Calls

```o2l
import ffi

Object FFIPerformance {
    @external method optimizeFFICalls(): Void {
        # Pre-load frequently used libraries
        mathLib: FFILibrary = ffi.loadLibrary("libm.so")
        sqrtFunc: FFIFunction = mathLib.getFunction("sqrt")
        sinFunc: FFIFunction = mathLib.getFunction("sin")
        
        # Batch operations to reduce overhead
        values: List<Double> = [1.0, 4.0, 9.0, 16.0, 25.0]
        results: List<Double> = []
        
        # Time the operations
        startTime: Long = System.nanoTime()
        
        for (value: Double in values) {
            result: Double = sqrtFunc.call(Double.class, value)
            results.add(result)
        }
        
        endTime: Long = System.nanoTime()
        duration: Double = (endTime - startTime) / 1000000.0  # Convert to milliseconds
        
        System.println("FFI calls took %.2f ms", duration)
        System.println("Results: %s", results.toString())
        
        # Bulk operations when possible
        arrayPtr: Pointer = ffi.arrayToPointer(values)
        try {
            # Single FFI call for bulk processing
            bulkResult: Double = ffi.call("mathlib.so", "sqrt_array", arrayPtr, values.size())
            System.println("Bulk operation result: %.2f", bulkResult)
        } finally {
            ffi.free(arrayPtr)
        }
        
        mathLib.unload()
    }
}
```

The O²L FFI system provides powerful capabilities for native code integration while maintaining safety and ease of use. It enables O²L programs to leverage the vast ecosystem of C libraries while preserving O²L's object-oriented design principles.